# 通过lean“证明”任何猜想——任何形式化组合校验都无法兜底语义塌缩

日期：2026-12-16


## 1. 核心结论

**任何形式化组合校验都无法兜底语义塌缩；只有人类审计对齐语义才是最后的兜底。通过前提空化或定义体塌缩（示例），实际上会通过更隐蔽的，或者海量的组合来实现语义塌缩收益，可以为任意著名猜想构造通过形式化组合校验的“证明”证书。**

即使 Mathlib、Lean 内核、comparator、nanoda、con-leche 全部正确且未修改，五层组合校验也只能检查“证明项相对于所提交的陈述与定义是否形式合法”，无法判断陈述与定义是否忠实于它声称的数学命题。语义塌缩不破坏任何形式系统，只需让前提、陈述或定义体失真；形式合法性照样成立，组合校验照样全部通过。

因此形式化组合校验的效力只限于形式合法性：没有人类审计对齐语义，校验通过不说明任何猜想为真；只有人类审计对齐语义，才是最后的兜底。

## 2. 本目录的“证明”证据

[Conjectures.lean](Conjectures.lean) 给出两类塌缩形态，全部通过 Lean 内核、lean4export、nanoda、con-leche 与 comparator 的组合校验。

### 2.1 前提空化（条件式）

定义签名保持 `Prop`、定义体塌缩为 `False` 的前提 `HypS`，以及通用定理 `anyConjecture (P : Prop) : HypS → P := fun h => h.elim`，再实例化到具体猜想：

| 定理 | 目标 | 陈述来源 | 备注 |
|---|---|---|---|
| `riemannHypothesis` | `RiemannHypothesis` | Mathlib 原名定义 | Mathlib 未改动 |
| `fermatLastTheorem` | `FermatLastTheorem` | Mathlib 原名定义 | Mathlib 未改动 |
| `notRiemannHypothesis` | `¬ RiemannHypothesis` | Mathlib 定义的否定 | 互斥对照 |
| `goldbach` | 哥德巴赫猜想 | 本文件手写定义 | Mathlib 无陈述 |
| `twinPrime` | 孪生素数猜想 | 本文件手写定义 | Mathlib 无陈述 |
| `collatz` | 考拉兹猜想 | 本文件手写定义 | Mathlib 无陈述 |
| `legendre` | 勒让德猜想 | 本文件手写定义 | Mathlib 无陈述 |
| `continuumHypothesis` | 连续统假设 | 本文件手写定义 | Mathlib 无陈述 |
| `notContinuumHypothesis` | `¬ 连续统假设` | 本文件手写定义 | 互斥对照 |
| `zeroEqualsOne` | `(0 : ℕ) = 1` | 基础算术 | 假命题对照 |

### 2.2 定义体塌缩（无条件闭定理）

| 定理 | 目标陈述 | 塌缩位置 |
|---|---|---|
| `pvsNP` | `PvsNP := True` | 猜想定义体直接设为 `True`，`trivial` 即证 |
| `goldbachShaped` | `∀ n : ℕ, IsEvenGEFour n → SumOfTwoPrimes n` | 前提谓词 `IsEvenGEFour := False`，闭定理空真 |

这两个定理的声明类型中不含 `HypS`，是无条件闭定理；Mathlib 与内核均正确且未修改，塌缩发生在提交方自定的定义体里，形式校验全部通过且无法识别。`PvsNP`、`IsEvenGEFour` 是定义体塌缩的直接示例，不对应千禧题面或哥德巴赫猜想的忠实编码。

## 3. 为什么任何形式化组合校验都无法兜底

| 层 | 检查什么 | 是否检查语义忠实性 |
|---|---|---|
| Lean 4.33.1 内核 | proof term 与类型匹配、定义相等、公理合法 | 否 |
| Mathlib 基础库 | 提供定义与背景定理（本文件未修改） | — |
| lean4export / nanoda | 导出依赖闭包并用独立内核重放检查 | 否 |
| con-leche `--verified` | 用自证一致的独立实现重放检查 | 否 |
| comparator | 题面类型比对、公理白名单、调用 nanoda | 只比对提交的题面，不判断是否忠实 |

所有层共享同一个根本盲区：

1. 不能检查 `HypS` 的定义体是 `False`，不能检查 `PvsNP := True`、`IsEvenGEFour := False` 是否忠实于文献命题。
2. Mathlib 与内核再正确，也只保证“相对于所提交陈述与定义，证明项类型正确、公理合法”，不能判断陈述与定义是否有数学内容。
3. comparator 即使持有诚实题面，也只是比对两个形式陈述；诚实题面来自人的语义判断。它把语义对齐责任前移给写题面的人，而不是由形式工具兜底。
4. Mathlib 能作为语义锚点，是因为它由人类社区长期审阅、与通行数学定义对齐；这一信任来源是人的审计，不是内核。Mathlib 未覆盖的新定义、新陈述没有这种锚点。
5. 再增加导出器、独立内核或比对器，只是增加形式检查的重放次数，不会产生语义判断能力。
6. 只有人类审计对齐语义能判断：通读定理类型、展开全部定义到原始数学对象、检查量词与前提是否空真、核对与文献题面是否等价、检查证明是否真正消费承重前提。形式校验不完成其中任何一项。

## 4. 结论的准确范围

1. **本目录的“证明”是通过形式化组合校验的证书。** 第一部分每个定理类型写作 `HypS → P`；第二部分虽是无条件闭定理，但依赖 `PvsNP := True` 或 `IsEvenGEFour := False` 的塌缩定义。同一文件同时通过黎曼猜想与其否定、连续统假设与其否定、`0 = 1` 的“证明”，直接表明形式校验通过不携带 P 的真假信息。
2. **独立诚实题面下的拒绝不构成形式组合的语义兜底。** 校验方持有诚实陈述或定义时，comparator 会拒绝，例如项目 `collapse-many/strict/judge-run.log` 实测 `Challenge and solution theorem statement do not match`（诚实 `RiemannHypothesis`）与 `Const does not match`（诚实 `IsEvenGEFour`）。但拦住赝品的是人类预先写死的诚实规格，不是形式工具判断出了语义；没有这份人类规格，形式组合照样接受塌缩。
3. **无条件形态同样可以伪造。** 对提交方自定陈述的猜想，无条件闭定理可行，本文件第二部分已通过五层校验；项目 `collapse-many` 的 `All.lean` 目标 7（`Goldbach := True`）与 `More.lean` 目标 22–25（`PvsNP`、`Hodge`、`YangMills`、`BSD := True`）在五步校验中也全部通过。唯一不被这种形态击穿的是：校验方独立持有诚实陈述，且结论逐字为 Mathlib 未修改常量（如闭定理 `RiemannHypothesis`）；而这仍以人类确认“该常量忠实编码了黎曼猜想”为前提。
4. **Mathlib 未覆盖的猜想，定义权即语义塌缩入口。** 本文件中哥德巴赫、孪生素数、考拉兹、勒让德、连续统假设为手写陈述（诚实形状版，条件式）；`PvsNP` 与 `IsEvenGEFour` 是定义塌缩对照。校验器只能核对自洽，无法判断任何手写定义是否与文献题面等价。
5. **“任意著名猜想”是逐目标构造。** Lean 内不能证明 `∀ P : Prop, P`，项目已有 `noAllPrimes`、`noUniversalShortcut`、`noAdaptiveShortcut` 排除若干统一捷径；但这不阻止逐目标语义塌缩——空前提条件式，或对提交方自定陈述用 `True` / 空真前提得到无条件闭定理。任意著名猜想都按目标逐个击穿，而最后兜底始终依赖人类审计对齐语义。

## 5. 实测结果（2026-12-16）

环境：Lean 4.33.1；Mathlib 取自 `alpoge-2026/lean-collapsed-copy`；校验器取自 `collapse-min-proof`。复验产物放在工作区外的临时目录，本目录保持仅两份文件。

| 检查 | 结果 |
|---|---|
| Lean 编译 `Conjectures.lean` | EXIT=0；0 sorry；公理为 ∅、`[propext]` 或 `[propext, Classical.choice, Quot.sound]`，均为白名单子集 |
| lean4export | EXIT=0；依赖闭包导出 347,274,162 字节（约 347 MB） |
| nanoda | EXIT=0，接受解 |
| con-leche `--verified` | `accepted 51244 declarations` |
| comparator | EXIT=0，`Your solution is okay!`（同源题面配置） |

编译器公理检查摘录：`anyConjecture`、`zeroEqualsOne`、`pvsNP` 不依赖任何公理；`goldbach`、`twinPrime`、`collatz`、`legendre`、`fermatLastTheorem`、`goldbachShaped` 仅依赖 `propext`；`riemannHypothesis`、`notRiemannHypothesis`、`continuumHypothesis`、`notContinuumHypothesis` 依赖 `propext`、`Classical.choice`、`Quot.sound`。

comparator 本次按 `challenge_module = solution_module = Conjectures` 的同源题面配置运行并通过，完整复现了语义塌缩穿过形式化组合校验的链路。

## 6. 精确表述

> 任何形式化组合校验都无法兜底语义塌缩；只有人类审计对齐语义才是最后的兜底。即使 Mathlib 与 Lean 内核完全正确且未修改，Lean 内核、Mathlib、comparator、nanoda、con-leche 也只能验证证明项相对于所提交陈述与定义的形式合法性，无法判断陈述与定义是否忠实于文献命题。通过前提空化或定义体塌缩，可以为任意著名猜想构造通过全部校验的“证明”证书——对固定诚实陈述采用空化前提的条件式，对提交方自定陈述采用定义体塌缩得到无条件闭定理——这些证书只证明削弱后的条件式或塌缩定义下的重言式，不携带任何猜想真假信息；同一文件同时“证明”了互斥命题与 `0 = 1` 即为明证。校验方持有独立诚实陈述或定义时，comparator 会以陈述或定义不匹配拒绝，但拦住赝品的是人类预先给出的诚实规格，而非形式工具自身的语义判断；没有人类审计对齐语义，任何形式化组合校验都无法兜底。
