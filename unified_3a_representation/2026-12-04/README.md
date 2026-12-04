# Unified 3A：从决策交互到统一场景认知

> 2026-12-04 · PROBE · 研究思考笔记，未启动实验。
>
> [完整机制推导与实验细节](DETAILS.md)

## 01｜为什么需要联合？

```mermaid
flowchart TD
    S["同一个场景"] --> A["AE：曝光与噪声"]
    S --> W["AWB：光源与颜色"]
    S --> F["AF：深度与清晰度"]
    A --> X["联合采集与成像"]
    W --> X
    F --> X
    X --> Q{"结果是否系统最优？"}
    Q --> I["信息不足：没有看懂场景"]
    Q --> G["目标冲突：局部最优不同"]
    Q --> T["训练冲突：梯度或价值估计"]
    classDef base fill:#e8f0fb,stroke:#4776ad,color:#17365d
    classDef risk fill:#fff1df,stroke:#c58c38,color:#68450b
    class A,W,F,X base
    class I,G,T risk
```

**联合不是目的。** 先区分场景信息不足、目标折中和训练冲突，再选择联合方式。

## 02｜现有 RL-3A：联合发生在哪里？

```mermaid
flowchart LR
    S["观测 / 历史"] --> E["AE Actor"]
    S --> F["AF Actor"]
    S --> W["AWB Actor"]
    E --> T["ISO / Shutter"]
    E --> P["Aperture"]
    F --> L["Focus"]
    W --> B["WB gain"]
    T --> CE["AE Critic"]
    P --> CE
    P --> CF["AF Critic"]
    L --> CF
    B --> CW["AWB Critic"]
    T -.-> CF
    T -.-> CW
    classDef act fill:#e8f0fb,stroke:#4776ad,color:#17365d
    classDef crit fill:#e4f3ed,stroke:#438a76,color:#194e40
    class E,F,W act
    class CE,CF,CW crit
    linkStyle 12,13 stroke:#c95555,stroke-width:2px,stroke-dasharray:5 4
```

实线：讨论中的现有动作路由；虚线：潜在的 AE→AF/AWB 依赖。R6 具体路由仍需源码复核。图中未展开 Actor loss 和反传。

```mermaid
flowchart TD
    A["切断跨任务梯度"] --> B["避免部分有害优化干扰"]
    A --> C["也可能失去有益指导"]
    B --> D{"冲突属于哪一类？"}
    C --> D
    D --> E["网络优化冲突"]
    D --> F["真实物理目标冲突"]
    E --> G["解耦 / 梯度处理"]
    F --> H["优先级 / 系统折中"]
    classDef good fill:#e4f3ed,stroke:#438a76,color:#194e40
    classDef risk fill:#fff1df,stroke:#c58c38,color:#68450b
    class B,G good
    class C,F,H risk
```

**判断：** 梯度冲突不一定是坏事；缺失的动作依赖也不能靠梯度投影恢复。需要区分共享参数梯度与 Critic→Actor 的动作梯度。

## 03｜哪些场景值得联合？

```mermaid
flowchart TD
    A["AE 改变采集条件"] --> B["光子数 / SNR"]
    A --> C["运动模糊"]
    A --> D["通道饱和"]
    A --> E["景深（可变光圈）"]
    B --> W["AWB：颜色观测可靠性"]
    D --> W
    B --> F["AF：对焦观测质量"]
    C --> F
    E --> F
    classDef act fill:#e8f0fb,stroke:#4776ad,color:#17365d
    classDef med fill:#fff1df,stroke:#c58c38,color:#68450b
    class A act
    class B,C,D,E med
```

| 场景 | 可能的联合价值 | 重点验证 |
|---|---|---|
| 正常光照静态 | 独立控制可能足够 | 联合是否反而退化 |
| 暗光静态 | 更多光子改善颜色、对焦观测 | SNR / AWB / AF |
| 暗光运动 | 光子与运动模糊折中 | Shutter / 模糊 / 追焦 |
| 逆光 HDR | 避免饱和与暗部信息不足 | 通道裁切 / ROI |
| 混合光源 | 共享光源、主体及可靠颜色区域 | AWB 误差 |
| 快速追焦 | 共享运动与深度；调整观测质量 | AF 误差 / hunting |
| 可变光圈 | 曝光与景深的真实耦合 | 主体清晰率 |
| 视频状态突变 | 共享时序状态与切换意图 | 收敛 / 闪烁 |

这些是**待验证的场景假设**，不是当前方案已确认的分场景收益。ISO 不增加光子；PDAF 及统计路径相关影响需以硬件和仿真能力为准。

## 04｜新 Idea：联合前移到 Feature

```mermaid
flowchart TB
    subgraph BASE["Baseline：决策层联合"]
      direction TB
      O1["当前与历史观测"] --> E1["AE Feature / Actor"]
      O1 --> W1["AWB Feature / Actor"]
      O1 --> F1["AF Feature / Actor"]
      E1 --> A1["联合动作 / Critic 指导"]
      W1 --> A1
      F1 --> A1
    end
    subgraph NEW["Proposed：认知层联合"]
      direction TB
      O2["当前与历史观测 + 相机状态 + 拍摄意图"] --> Z["Decision-sufficient Feature"]
      Z --> E2["AE Policy"]
      Z --> W2["AWB Policy"]
      Z --> F2["AF Policy"]
      E2 --> A2["协调的联合动作"]
      W2 --> A2
      F2 --> A2
      J["统一系统目标（训练期）"] -.-> E2
      J -.-> W2
      J -.-> F2
    end
    A1 ~~~ O2
    classDef base fill:#edf0f3,stroke:#8793a1,color:#293743
    classDef proposed fill:#e4f3ed,stroke:#438a76,color:#194e40
    class E1,W1,F1,A1 base
    class Z,E2,W2,F2,A2,J proposed
```

**核心假设：** 充分且统一的信息 + 一致的系统目标，可能让独立 Policy 输出协调动作，而不必显式交换当前 Action。

以暗光运动人像为例：

```mermaid
flowchart TD
    S["暗光 + 快速运动 + 人物主体"] --> Z["共享认知：速度、深度、光源、主体重要性、观测可靠性"]
    Z --> A["AE：考虑运动风险和光子预算"]
    Z --> W["AWB：利用可信颜色区域"]
    Z --> F["AF：预测主体位置和深度"]
    A --> J["同一拍摄目标：清晰、自然的人像"]
    W --> J
    F --> J
    classDef proposed fill:#e4f3ed,stroke:#438a76,color:#194e40
    class Z,J proposed
```

Feature 可以减少信息缺失，但不能消除光子与模糊的物理折中。独立输出不等于独立优化。

## 05｜3A Brain 应该学习什么？

```mermaid
flowchart TD
    I["RAW / Preview / 历史动作 / Metadata"] --> Z["3A Brain"]
    Z --> A["成像参数解耦：场景 vs 当前相机设置"]
    Z --> B["物理认知：光照、深度、运动"]
    Z --> C["目标认知：主体、意图、优先级"]
    Z --> D["未来预测：光照、运动、深度变化"]
    Z --> E["动作后果：SNR、饱和、模糊、AF/WB 可靠性"]
    A --> F["面向控制的统一表征"]
    B --> F
    C --> F
    D --> F
    E --> F
    F --> P["AE / AWB / AF 独立策略"]
    classDef cur fill:#e8f0fb,stroke:#4776ad,color:#17365d
    classDef pred fill:#fff1df,stroke:#c58c38,color:#68450b
    class A,B,C cur
    class D,E pred
```

蓝色：当前场景认知；橙色：预测与反事实能力（后续探索）。目标是决策充分性，而非重建全部视觉细节。物理量不必全部显式监督。

## 06｜下一步：先验证问题，再选择模型

```mermaid
flowchart TD
    A["A. 现有方案的分场景收益分析"] --> B["固定状态，扫描 AE 动作"]
    B --> C{"对 AF / AWB 有可利用影响？"}
    C -->|有| D["原 Critic → 扩展输入 → 跨任务指导"]
    C -->|未发现| E["核查环境能力与场景覆盖"]
    A --> F["B. Oracle Feature：信息是否充分？"]
    F --> G["2×2：信息 × 优化目标"]
    G --> H{"接近显式 Action 联合？"}
    H -->|是| I["学习可部署 Feature"]
    H -->|否| J["检查信息、目标、策略协调"]
    I --> K{"当前状态是否足够？"}
    K -->|不足且预测有价值| L["C. 探索 World Model"]
    K -->|足够| M["保持更简单的表征与控制"]
    classDef step fill:#e8f0fb,stroke:#4776ad,color:#17365d
    classDef next fill:#e4f3ed,stroke:#438a76,color:#194e40
    class A,F,G step
    class I,L,M next
```

最小 Feature 验证矩阵（独立 Actor，无显式 Action 交互）：

| | 原任务目标 | 统一系统目标 |
|---|---|---|
| 当前 Feature | B0 | B2 |
| 当前 + Oracle Feature | B1 | B3 |

B1−B0：信息价值；B2−B0：目标价值；B3−B2：统一目标下的信息价值。再与同输入、同系统目标的显式联合方案比较。Oracle 不代表实际可观测能力。

## 07｜暂停点：继续思考的三个问题

```mermaid
flowchart TD
    A["现有联合：在哪些场景有效？为什么？"] --> B["如果信息充分，哪些交互仍不可替代？"]
    B --> C["什么是决策充分的 Feature？"]
    C --> D["再决定是否引入预测与 World Model"]
```

本次只归档思路，不启动实验。未重新审核 R6 源码、未进行系统查新、未确认分场景收益。完整细节及限定见 [DETAILS.md](DETAILS.md)。
