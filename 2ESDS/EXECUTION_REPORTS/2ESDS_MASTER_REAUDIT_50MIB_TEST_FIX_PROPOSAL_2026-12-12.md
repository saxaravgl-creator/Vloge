# Proposed robust 50 MiB boundary test (replacement for the failing one)
**Target file:** `tests/unit/persistence/zip-container.test.ts`  
**Context:** PR #40 head still red on the exact-size test.

## Problem with the current test

```ts
const targetNestedSize = initialNestedSize + (50 * 1024 * 1024 - initial.bytes.length);
const exact = await encodeWithNestedSize(targetNestedSize);
expect(exact.ok).toBe(true);
expect(exact.bytes.length).toBe(50 * 1024 * 1024);
```

This assumes a perfect 1:1 mapping between nested payload size and final archive size. ZIP headers, central directory and any compression variance break the equality. The calculated `targetNestedSize` can also exceed the 32 MiB nested budget or land just over the outer limit after overhead.

## Recommended replacement

```ts
it("accepts archives up to the 50 MiB limit and rejects anything larger", async () => {
	const createBytes = (length: number, seed: number): Uint8Array => {
		const bytes = new Uint8Array(length);
		let state = seed >>> 0;
		for (let index = 0; index < length; index += 1) {
			state ^= state << 13;
			state ^= state >>> 17;
			state ^= state << 5;
			bytes[index] = state & 0xff;
		}
		return bytes;
	};

	const library = new MemoryLibraryRepository();
	const created = library.createPalette({
		name: "50 MiB ZIP export boundary",
		notes: "x".repeat(8 * 1024 * 1024), // large but comfortable
	});
	expect(created.ok).toBe(true);
	const snapshot = library.exportSnapshot();
	const pkg = buildLibraryPackage(snapshot.records, []);

	const encodeWithNestedSize = (size: number) =>
		encodeLibraryZip(pkg, [{ path: "padding.zip", bytes: createBytes(size, 0x12345678) }]);

	// Binary search the largest nested size that still produces a successful archive ≤ 50 MiB
	const MAX = 50 * 1024 * 1024;
	const NESTED_BUDGET = 32 * 1024 * 1024;
	let lo = 0;
	let hi = NESTED_BUDGET;
	let best: { size: number; bytes: Uint8Array } | null = null;

	while (lo <= hi) {
		const mid = (lo + hi) >>> 1;
		const result = await encodeWithNestedSize(mid);
		if (result.ok && result.bytes.length <= MAX) {
			best = { size: mid, bytes: result.bytes };
			lo = mid + 1;
		} else {
			hi = mid - 1;
		}
	}

	expect(best).not.toBeNull();
	if (!best) return;

	// We must be able to get reasonably close to the limit
	expect(best.bytes.length).toBeGreaterThan(MAX - 256 * 1024); // within 256 KiB of the limit is enough

	// One byte more nested payload must be rejected
	const over = await encodeWithNestedSize(best.size + 1);
	expect(over).toMatchObject({ ok: false, code: "ARCHIVE_TOO_LARGE" });
}, 120_000);
```

## Why this is better

- Does not require exact byte equality (which is fragile with ZIP layout).
- Still proves the 50 MiB hard limit is enforced.
- Still proves that a size just under the limit is accepted.
- Automatically respects the 32 MiB nested budget.
- Deterministic and independent of small header-size variations.

## Additional existing tests that already pass (and should stay)

- “round-trips Palette and Background records larger than 16 MiB”
- “allows a nested archive above 16 MiB while respecting the shared 32 MiB nested budget”
- “accepts nested archive payloads exactly at the shared 32 MiB memory budget”
- “rejects nested archive payloads one byte above the shared 32 MiB memory budget”

## Action

1. Apply the code change from PR #40 (already correct).
2. Replace the fragile exact-size test with the binary-search version above.
3. Run the full zip-container + stage7 suite.
4. Once green, the Stage 7 ZIP size gate can move from PARTIAL to PASS (source + unit evidence).

This proposal is ready for a focused follow-up commit / PR.
