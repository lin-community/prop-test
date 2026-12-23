# prop-test

零依赖、纯 Lin 实现的属性测试（Property-Based Testing）库，内置确定性 `SplitMix64` 随机数生成器、可组合生成器、自动最小反例缩减（Shrinking）与有界状态机模型检查。

## 特性

- **零依赖纯 Lin**：无 FFI、无 `unsafe`、无外部依赖，最低兼容 `lin = ">=0.20.0"`。
- **比特级确定性复现**：相同 `seed` 在每次运行中产生完全一致的测试序列、失败轮次与缩减结果。
- **自动最小反例缩减**：支持 `maxShrinkSteps` 预算上限的贪心缩减，内置 `I64`、`U64`、`Bool`、`String`（严格沿 UTF-8 码点边界切分）、`List[U8]` 与 `List[T]` 缩减策略。
- **可组合生成器**：提供 `Gen.IntRange`、`Gen.Bool`、`Gen.AsciiString`、`Gen.Bytes`、`Gen.ListOf`、`Gen.OneOf`，以及直接调用的 `Gen*` 函数与可复用缓冲的 `GenBytesInto`。
- **零 GC `SplitMix64`**：独立 `@file:NoGC` 的 `SplitMix64` PRNG 与 `SplitMix64Next` 核心函数，提供无偏闭区间/半开区间整数生成。
- **有界状态机模型检查**：`CheckModel` 对参考模型与被测系统执行随机命令序列比对，失败后按二进制分块移除自动缩减出最小复现命令序列。

## 快速上手

在 `lin.toml` 中引入依赖（包进入官方索引后）：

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

### 有界状态机模型检查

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

## 公开 API 概览

- **核心类型**：`PropConfig`、`PropFailure[T]`、`PropOutcome[T]`（`Passed(I64)` / `Failed(PropFailure[T])`）、`FormatFailureHeader`、`FormatOutcome`、`IsPassed`、`IsFailed`、`VERSION`
- **执行器**：`CheckForAll[T]`、`CheckForAllWithSplitMix[T]`
- **缩减器**：`ShrinkI64`、`ShrinkU64`、`ShrinkBool`、`ShrinkString`、`ShrinkBytes`、`ShrinkList[T]`
- **随机数**：`SplitMix64`（`FromSeed`、`State`、`NextU64`、`NextI64`、`NextRangeInclusive`、`NextRange`、`NextBool`、`NextF64`、`ForkSeed`）、`SplitMix64Next`
- **生成器**：`Gen.{IntRange, Bool, AsciiString, Bytes, ListOf, OneOf}`、`GenIntRange`、`GenBool`、`GenAsciiString`、`GenBytes`、`GenBytesInto`、`GenListOf`、`GenOneOf`、`ClampGenLen`、`MAX_GEN_LEN`
- **模型检查**：`ModelConfig`、`ModelFailure[C]`、`ModelOutcome[C]`、`CheckModel[C, M, S]`、`ClampModelSteps`、`MAX_MODEL_STEPS`

## 性能基线

在 `Lin 0.20.2`（`aarch64-macos`，`samples=5, warmup=50ms, time=200ms`）下执行 `lin bench . --samples 5 --time 200ms` 实测结果：

| 基准测试 | Median | +/- | Mean | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchGenIntList1k` | 135.2 us | 16.6% | 145.8 us | 7.9 KB | 2 |
| `BenchShrinkInt100` | 408.6 us | 13.7% | 363.5 us | 67.3 KB | 200 |
| `BenchGenAsciiStrings` | 476.4 us | 42.4% | 568.8 us | 8.4 KB | 193 |
| `BenchCheckForAll200` | 18.2 us | 15.8% | 18.2 us | 0 B | 0 |

## 已知限制

- **基于 `shrinkFn` 的贪心缩减**：未内置集成式字节流缩减树（类似 Hypothesis）；跨多字段强耦合不变量建议传入自定义 `shrinkFn`。
- **逐元素缩减长度阈值**：`ShrinkString`、`ShrinkBytes` 与 `ShrinkList` 仅在长度 `<= 32` 时枚举单元素简化/缩减（更长输入仍会执行二进制分块删除，每层最多 32 个候选以控制耗时）。
- **长度安全上限**：生成器长度统一钳制在 `MAX_GEN_LEN`（`1048576`），模型检查命令序列长度钳制在 `MAX_MODEL_STEPS`（`4096`）。
- **`I64_MAX` 边界取模路径**：当 `GenIntRange` 传入 `max == I64_MAX` 时为避免有符号溢出采用 `NextU64() % span`，仅在区间跨度无法整除 `2^64` 时存在可忽略偏差。
- **工具链与语法说明**：基于 [Lin](https://github.com/linlang-dev/lin) `0.20.2` 验证（`lin = ">=0.20.0"`）；由于 Lin 要求闭包形参 `var` 修饰符与签名严格一致，传给 `CheckForAll` 的常量生成器闭包需写作 `(var _) => value`。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
