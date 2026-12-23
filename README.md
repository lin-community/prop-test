# prop-test

Zero-dependency pure-Lin property-based testing library featuring a deterministic `SplitMix64` PRNG, composable generators, automatic minimal counterexample shrinking, and bounded state-machine model checking.

## Features

- **Zero dependencies & pure Lin**: No FFI, no `unsafe`, no external packages (`lin = ">=0.20.0"`).
- **Deterministic replay**: Same `seed` reproduces identical test sequences, failing iterations, and shrunk counterexamples bit-for-bit across runs.
- **Automatic shrinking**: Greedy shrinking with configurable `maxShrinkSteps` budget for `I64`, `U64`, `Bool`, `String` (UTF-8 codepoint boundary safe), `List[U8]`, and `List[T]`.
- **Composable generators**: `Gen.IntRange`, `Gen.Bool`, `Gen.AsciiString`, `Gen.Bytes`, `Gen.ListOf`, `Gen.OneOf`, plus direct `Gen*` helpers and `GenBytesInto` for buffer reuse.
- **Deterministic `SplitMix64`**: Zero-GC (`@file:NoGC`) `SplitMix64` PRNG and `SplitMix64Next` kernel with unbiased inclusive/half-open integer ranges.
- **Bounded model checking**: `CheckModel` compares a reference model against a system under test across generated command sequences and shrinks failing sequences by binary chunk removal.

## Quick Start

Add `prop-test` to your `lin.toml` (once published to the package index):

```toml
[dependencies]
prop_test = { pkg = "lin-community/prop-test", version = ">=0.1.0" }
```

```lin
import std.testing
import prop_test

@Test
fun TestBoundaryShrink(t: ^testing.Test) {
	let cfg = prop_test.PropConfig{
		iterations: 200
		maxShrinkSteps: 200
		seed: 42u64
	}
	let outcome = prop_test.CheckForAll[I64](
		cfg,
		(var rng) => prop_test.GenIntRange(var rng, 0, 1000000),
		prop_test.ShrinkI64,
		(x) => x <= 10,
	)
	match outcome {
		.Passed(_) => t.Fail("expected failure")
		.Failed(f) => {
			t.Equal(f.seed, 42u64)
			t.Equal(f.shrunk, 11)
		}
	}
}
```

### Bounded State-Machine Model Checking

```lin
let cfg = prop_test.ModelConfig{
	iterations: 200
	maxSteps: 24
	maxShrinkSteps: 100
	seed: 42u64
}
let out = prop_test.CheckModel[I64, I64, I64](
	cfg,
	(var rng) => prop_test.GenIntRange(var rng, 0, 1),
	=> 0,
	=> 0,
	(var model, var sut, cmd) => {
		if cmd == 0 {
			model = 0
			sut = 0
		} else {
			model += 1
			sut += 1
		}
		model == sut
	},
)
```

## Public API Summary

- **Types**: `PropConfig`, `PropFailure[T]`, `PropOutcome[T]` (`Passed(I64)` / `Failed(PropFailure[T])`), `FormatFailureHeader`, `FormatOutcome`, `IsPassed`, `IsFailed`, `VERSION`
- **Runners**: `CheckForAll[T]`, `CheckForAllWithSplitMix[T]`
- **Shrinking**: `ShrinkI64`, `ShrinkU64`, `ShrinkBool`, `ShrinkString`, `ShrinkBytes`, `ShrinkList[T]`
- **RNG**: `SplitMix64` (`FromSeed`, `State`, `NextU64`, `NextI64`, `NextRangeInclusive`, `NextRange`, `NextBool`, `NextF64`, `ForkSeed`), `SplitMix64Next`
- **Generators**: `Gen.{IntRange, Bool, AsciiString, Bytes, ListOf, OneOf}`, `GenIntRange`, `GenBool`, `GenAsciiString`, `GenBytes`, `GenBytesInto`, `GenListOf`, `GenOneOf`, `ClampGenLen`, `MAX_GEN_LEN`
- **Model Checking**: `ModelConfig`, `ModelFailure[C]`, `ModelOutcome[C]`, `CheckModel[C, M, S]`, `ClampModelSteps`, `MAX_MODEL_STEPS`

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on `Lin 0.20.2` (`aarch64-macos`, `samples=5, warmup=50ms, time=200ms`):

| Benchmark | Median | +/- | Mean | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchGenIntList1k` | 135.2 us | 16.6% | 145.8 us | 7.9 KB | 2 |
| `BenchShrinkInt100` | 408.6 us | 13.7% | 363.5 us | 67.3 KB | 200 |
| `BenchGenAsciiStrings` | 476.4 us | 42.4% | 568.8 us | 8.4 KB | 193 |
| `BenchCheckForAll200` | 18.2 us | 15.8% | 18.2 us | 0 B | 0 |

## Known Limitations

- **Greedy shrinking (no integrated shrink trees)**: Shrinking uses type-directed candidate generators (`shrinkFn`) rather than Hypothesis-style byte-stream shrink trees; complex coupled invariants across multiple fields should supply a custom `shrinkFn`.
- **Single-char simplification cap**: `ShrinkString`, `ShrinkBytes`, and `ShrinkList` perform single-element simplification/shrinking only when length `<= 32` (longer inputs still undergo binary chunk removal with at most 32 candidates per level to keep runtime bounded).
- **Length clamping**: Generated sequences clamp requested lengths to `MAX_GEN_LEN` (`1048576`) and model command sequences clamp to `MAX_MODEL_STEPS` (`4096`).
- **Extreme `I64_MAX` modulo range path**: When `GenIntRange` is called with `max == I64_MAX`, it avoids signed overflow via `NextU64() % span`, which introduces negligible bias only for spans that do not evenly divide `2^64`.
- **Language version**: Tested against [Lin](https://github.com/linlang-dev/lin) `0.20.2` (`lin = ">=0.20.0"`). Because Lin 0.20.2 requires closure `var` annotations to match parameter mutability, constant generator lambdas passed to `CheckForAll` must be written `(var _) => value`.

## License

Apache-2.0. See [LICENSE](LICENSE).
