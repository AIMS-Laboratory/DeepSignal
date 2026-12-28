# DeepSignal —— 交通信号控制模型家族

[English README](README.md)

**DeepSignal** 是 AIMS Laboratory 面向**交通信号控制**的模型品牌，涵盖相位决策、周期配时与视觉控制。本页是 DeepSignal 各产品系列的统一入口。

## 产品系列

| 系列 | 主要用途 | 已发布模型 | 详细介绍 | 发布时间 |
|---|---|---|---|---|
| **DeepSignal Phase** | 预测下一信号相位及其持续时间 | DeepSignal-Phase-4B-V1 | [Phase 模型](#deepsignal-phase-4b-v1) | 2025-12-16 |
| **DeepSignal CyclePlan** | 分配下一信号周期各相位的绿灯时间 | DeepSignal-CyclePlan-4B-V1 | [CyclePlan V1](#deepsignal-cycleplan-4b-v1) | 2026-02-22 |
| **DeepSignal CyclePlan** | 分配下一信号周期各相位的绿灯时间 | DeepSignal-CyclePlan-4B-V1.2 | [CyclePlan V1.2](#deepsignal-cycleplan-4b-v12) | 2026-07-01 |
| **DeepSignal S1** | 根据路口摄像头画面与当前信号状态直接选择信号动作 | DeepSignal-S1-1.0 | [S1 发布页](https://github.com/AIMS-Laboratory/DeepSignal-S1/blob/main/README.zh-CN.md) | [2026-10-26](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/tag/v1.0.0) |
| **DeepSignal S1 1.2** | 由多模态大模型选择延长绿灯或切换放行方向 | DeepSignal-S1-1.2 | [版本介绍](#deepsignal-s1-12) · [v1.2.0 发布页](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/tag/v1.2.0) | [2026-12-26](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/tag/v1.2.0) |

*Phase V1 按原名 DeepSignal-4B-V1 的首次发布日期列出。S1 系列采用对应 GitHub Release 的发布日期。*

**模型下载（Hugging Face）：** [Phase 与 CyclePlan](https://huggingface.co/AIMS2025/DeepSignal) · [S1](https://huggingface.co/AIMS2025/DeepSignal-S1)。访问要求以各模型页面为准。

S1 是 DeepSignal 模型家族中的视觉决策系列，其发布页、代码、评测结果与复现说明在独立的 [DeepSignal-S1 仓库](https://github.com/AIMS-Laboratory/DeepSignal-S1)维护。

### DeepSignal S1 1.2

**下一轮绿灯，给谁？** DeepSignal S1 1.2 是专为交通信号控制训练的多模态大模型。它结合各进口的视频画面、车流变化和当前信号状态，在安全规则允许的范围内，直接选择延长绿灯或切换放行方向。

**[打开互动演示](https://huggingface.co/spaces/AIMS2025/DeepSignal-S1-Demo?lang=zh)** 先选放行方向，再看 S1 的两次仿真回放。拖动 16 分钟时间轴，对比过线数和车均延误。

**[五路口写实仿真合辑 · 58 秒 · YouTube](https://www.youtube.com/shorts/fb08_fN-iik)** CARLA 同机位同步回放，上方为 S1 1.2，下方为优化固定配时。

**在 YouTube 观看** · [标准十字路口](https://youtu.be/pKZ02dfRyZc) · [丁字路口](https://youtu.be/NK9HRN6eI0w) · [信控环岛](https://youtu.be/6OfmdpQTgK8) · [五叉路口](https://youtu.be/aLVdZVtMH80) · [Y 形三叉路口](https://youtu.be/KdDKxorQ9v0) · [26 秒竖屏短片](https://www.youtube.com/shorts/APoifCzqlsc)

在一场 16 分钟的单路口仿真中，两套方案共用 439 辆车的发车计划。与事先用历史车流优化的固定配时相比，S1 在高峰结束时累计多过线 **37 辆**，全程结束时多过线 **2 辆**。本场车均延误从 **70.1 秒降至 39.0 秒**，减少 **44.4%**。

**标准十字路口** · [模型介绍与对照方法](https://github.com/AIMS-Laboratory/DeepSignal-S1/blob/d30860b0ab06f629ea506e86a21bfcf4be1e9383/docs/s1-1.2/README.zh-CN.md) · [90 秒中文短片](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-90s-zh.mp4) · [16 分钟双语原速回放](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-16min-zh-en.mp4) · [v1.2.0 发布与下载](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/tag/v1.2.0)

**其他四种路口 · 每段 90 秒，含中英文字幕**

- 车均延误 · [丁字路口](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-01-t-junction-90s-zh-en.mp4) · [信控环岛](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-02-signalized-roundabout-90s-zh-en.mp4)
- 累计过线车辆数和累计停车时间 · [五叉路口](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-03-five-way-intersection-90s-zh-en.mp4) · [Y 形三叉路口](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-04-y-junction-90s-zh-en.mp4)

每个路口的两种方案共用一份发车计划。固定配时仅用历史车流优化，本场车流未参与选优。

本次发布提供演示和汇总数据，未附 1.2 模型权重。

---

以下文档介绍 Phase 与 CyclePlan 模型。本仓库同时包含基于 SUMO 的仿真评估环境与 MCP Server，用于让大模型与交通仿真进行闭环交互，以评估各个基准信控模型/算法的效果，并与 DeepSignal 模型进行对比。本仓库暂不包含用以微调大模型的代码。

## 团队信息

- **团队名称**：AIMSLab
- **团队成员**：Feng Xiao, Da Lei, Lu Li, Yuzhan Liu, Jinyou Chi, Yabang Wang. (感谢Minyu Shen和Dapeng Zhang在本项目真实场景部署中的贡献) 
- **团队负责人（leader）**：Feng Xiao（个人主页：<https://bs.scu.edu.cn/guanlikexue/202403/9185.html>）
- **联系邮箱**：<trains.ai.lab@gmail.com>


## 核心思路：离线学习 + 在线学习

我们采用”离线 + 在线”的两阶段微调流程：

- **离线学习（SFT）**：监督微调，让模型学会交通状态分析、控制策略建议、输出格式约束等。
- **在线学习（RL + SUMO 交互）**：模型在 SUMO 仿真中与环境交互，通过强化学习进一步优化信号控制决策。

## DeepSignal-Phase-4B-V1

DeepSignal-Phase-4B-V1 专为**下一信号相位预测**设计。给定路口当前的交通场景和状态，预测下一个激活的信号相位及其持续时间。

**Prompt 示例：**

```
你是一位交通管理专家。你可以运用你的交通常识知识来解决交通信号控制任务。
根据给定的交通场景和状态，优化下一个信号相位及其持续时间。
你必须直接回答，格式必须是：下一个信号相位：{数字}，持续时间：{秒数}秒
其中数字是相位索引（从0开始），秒数是持续时间（通常在20-90秒之间）。
```

## DeepSignal-CyclePlan-4B-V1

DeepSignal-CyclePlan-4B-V1 专为**信号周期配时优化**设计。它接收下一周期的预测交通状态数据作为输入，输出各相位的绿灯时间分配。

**System Prompt：**

```
你是交通信号配时优化专家。
请认真分析预测得到的下个周期各个相位的交通状态，给出下个周期的配时方案，并给出你的推理过程。
将推理过程放在 <start_working_out> 和 <end_working_out> 之间。
然后，将你的最终方案放在 <SOLUTION> 和 </SOLUTION> 之间。
```

**User Prompt（模板）：**

```
【cycle_predict_input_json】{
  “prediction”: {
    “as_of”: “<时间戳>”,
    “phase_waits”: [
      {
        “phase_id”: <int>,
        “pred_saturation”: <float>,
        “min_green”: <int>,
        “max_green”: <int>,
        “capacity”: <int>
      }
      // ... 更多相位
    ]
  }
}【/cycle_predict_input_json】

任务(必须完成):
主要基于 prediction.phase_waits 的 pred_saturation(已计算),在满足硬约束前提下输出下一周期各相位最终绿灯时间 final(单位:秒)。

字段说明(仅说明含义):
- prediction.phase_waits[*].min_green / max_green:秒。
- prediction.phase_waits[*].pred_saturation:预测饱和度(pred_wait / capacity)。
- prediction.phase_waits[*].capacity:相位容量(车辆容纳数)。

硬约束(必须满足):
1) 相位顺序固定:严格按 prediction.phase_waits 的顺序输出;不可跳相、不可重排。
2) 每相位约束:final 必须满足 prediction.phase_waits[*].min_green ≤ final ≤ prediction.phase_waits[*].max_green。
3) final 必须为整数秒。

提示(非硬约束):
- capacity 仅供参考,最终决策以 pred_saturation 为主。

输出格式:
1) JSON 顶层必须是数组(list);数组长度必须等于 prediction.phase_waits 的长度。
2) 数组元素必须为对象:{“phase_id”: <int>, “final”: <int>};不允许输出其它字段。
```

**输入格式**：JSON 包装在 `【cycle_predict_input_json】...【/cycle_predict_input_json】` 标签内，包含各相位的预测饱和度、最小/最大绿灯时间约束和容量信息。其中 `pred_saturation = pred_wait / capacity`，`pred_wait` 为预测的下一周期该相位的等待车辆数，可通过预测模型（如 LSTM、TCN）基于历史交通数据进行预测。

**输出格式**：一个 JSON 对象数组 `[{“phase_id”: <int>, “final”: <int>}, ...]`，为每个相位分配最终的绿灯时间（秒）。

## DeepSignal-CyclePlan-4B-V1.2

DeepSignal-CyclePlan-4B-V1.2 是 CyclePlan 系列的后续版本更新，适用于 `llama.cpp`、LM Studio 等 GGUF 兼容本地推理环境。它延续 V1 的周期级控制目标：输入某个路口各相位的预测交通状态与绿灯约束后，输出下一信号周期中每个相位的最终绿灯时长。

该版本基于 Qwen3 4B 架构，主要用于 SUMO 仿真、交通信号配时研究和本地控制器原型验证。评测时使用 DeepSignal 风格 prompt：模型先给出极简推理，再将最终 JSON 配时方案放在 `<SOLUTION>...</SOLUTION>` 内。

**System Prompt：**

```
你是交通信号配时优化专家。
```

**User Prompt（模板）：**

```
【cycle_predict_input_json】{
  "prediction": {
    "as_of": "<时间戳>",
    "phase_waits": [
      {
        "phase_id": <int>,
        "pred_wait": <float>,
        "pred_saturation": <float>,
        "min_green": <int>,
        "max_green": <int>,
        "capacity": <int>
      }
      // ... 更多相位
    ]
  }
}【/cycle_predict_input_json】

任务（必须完成）：
基于 prediction.phase_waits 的 pred_saturation，在满足全部硬约束前提下，输出下一周期各相位最终绿灯时间 final（单位：秒）。

输入字段说明：
- prediction.phase_waits[*].min_green / max_green：绿灯时长上下限，单位秒。
- prediction.phase_waits[*].pred_wait：预测等待车辆数。
- prediction.phase_waits[*].pred_saturation：预测饱和度（pred_wait / capacity）。
- prediction.phase_waits[*].capacity：相位容量，仅供参考。

硬约束（必须满足）：
1) 相位顺序固定：严格按 prediction.phase_waits 的顺序考虑并输出；不可跳相、不可重排。
2) 每相位约束：final 必须满足 prediction.phase_waits[*].min_green <= final <= prediction.phase_waits[*].max_green。
3) final 必须为整数秒。

决策提示（非硬约束）：
- 最终决策以 pred_saturation 为主，capacity 仅供参考。

输出要求（必须严格遵守）：
1) 必须先输出 <start_working_out>...</end_working_out>，其中只写思考分析过程，不要输出最终 JSON。
2) 随后输出 <SOLUTION>...</SOLUTION>；<SOLUTION> 内只允许最终 JSON，不允许其它文本。
3) JSON 顶层必须是对象(dict)，键为相位ID的字符串，值为整数秒，键必须使用双引号。
4) 必须覆盖 prediction.phase_waits 中所有相位ID，不能缺少或多余。
5) 除 <start_working_out>...</end_working_out> 与 <SOLUTION>...</SOLUTION> 外，不允许输出任何其它文本。
```

**输入格式**：JSON 包装在 `【cycle_predict_input_json】...【/cycle_predict_input_json】` 标签内，包含 `prediction.phase_waits` 下的 `phase_id`、`pred_wait`、`pred_saturation`、`min_green`、`max_green` 和 `capacity`。其中 `pred_saturation = pred_wait / capacity`。

**输出格式**：先输出推理块，再在 `<SOLUTION>...</SOLUTION>` 内输出 JSON 对象，例如 `<SOLUTION>{"1": 55, "2": 30}</SOLUTION>`；其中键为相位 ID 字符串，值为该相位最终绿灯时长的整数秒。

## 更新日志

- **2025-12-16**：发布 DeepSignal-4B-V1（下一信号相位预测模型）。
- **2026-02-22**：原模型更名为 **DeepSignal-Phase-4B-V1**；发布 **DeepSignal-CyclePlan-4B-V1**（信号周期配时优化模型）。
- **2026-07-01**：发布 **DeepSignal-CyclePlan-4B-V1.2**。
- **2026-12-26**　发布 [DeepSignal S1 1.2（v1.2.0）](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/tag/v1.2.0)，提供中英文介绍、独立仿真演示和逐秒数据。

## 场景（训练 vs 未参与训练的评估）

在线交互训练使用 `scenarios/` 目录下的多个城市/路网场景；评估时我们使用**未参与训练**的场景，在 SUMO 中做仿真评估以检验泛化能力。

| 城市/区域 | 案例目录 | 配置文件 | 信号交叉口数量* | 用途 | 备注 |
|---|---|---:|---:|---|---|
| Bad Hersfeld | `BadHersfeld_osm_osm` | `osm.sumocfg` | 24 | 训练 | OSM |
| Bologna | `bologna_acosta_run` | `run.sumocfg` | 16 | 训练 | Acosta |
| Bologna | `bologna_joined_run` | `run.sumocfg` | 29 | 训练 | Joined |
| Bologna | `bologna_pasubio_run` | `run.sumocfg` | 15 | 训练 | Pasubio |
| Doerpfeldstr | `Doerpfeldstr_all_modes` | `all_modes.sumocfg` | 10 | 训练 | Doerpfeldstr |
| PORT tutorial | `port_tutorials_port_brunswick_osm` | `osm.sumocfg` | 20 | 训练 | Brunswick OSM |
| Arterial 4×4 | `arterial4x4` | `arterial4x4.sumocfg` | 16 | 训练 | 合成 |
| Grid 4×4 | `grid4x4` | `grid4x4.sumocfg` | 16 | 训练 | 合成 |
| Cologne | `cologne1` | `cologne1.sumocfg` | 1 | 评估 | 未参与训练 |
| Cologne | `cologne3` | `cologne3.sumocfg` | 3 | 评估 | 未参与训练 |
| Cologne | `cologne8` | `cologne8.sumocfg` | 8 | 评估 | 未参与训练 |
| Ingolstadt | `ingolstadt1` | `ingolstadt1.sumocfg` | 1 | 评估 | 未参与训练 |
| Ingolstadt | `ingolstadt21` | `ingolstadt21.sumocfg` | 24 | 评估 | 未参与训练 |
| Ingolstadt | `ingolstadt7` | `ingolstadt7.sumocfg` | 7 | 评估 | 未参与训练 |
| Chengdu | `sumo_llm` | `osm.sumocfg` | 46 | 评估 | 未参与训练 |

`*`：不同交叉口与不同交通流量情况一共组成了22561个训练场景及2000个评估场景。

## SUMO仿真平台实验对比

### 评估指标

我们在 SUMO 仿真中对路口进行评估，核心指标包括：

- **平均饱和度**（`average_saturation`）
- **平均累积排队长度**（`average_cumulative_queue_length`）
- **平均车通量**（veh/5min）
- **平均响应时间**（s；仅大模型）

#### 指标计算方式（公式）

令 $t$ 表示时间窗口内的仿真步，$l$ 表示某路口受控车道。

- 单车道/单进口道通行能力（饱和通行能力）：
  - $c_l = s_l \cdot \dfrac{g_l}{C}$
  - 其中 $s_l$ 为饱和流率（veh/h/ln，常取 1800–1900，或由现场标定）， $g_l$  为有效绿灯时间（s，需要扣除启动损失与清空损失）， $C$  为信号周期（s）。
- 单车道饱和度（饱和度系数， $v/c$ ）：
  - $X_{t,l}=\dfrac{v_{t,l}}{c_l}=\dfrac{v_{t,l}}{s_l\cdot (g_l/C)}$
  - 其中 $v_{t,l}$ 为时间窗口内在车道 $l$ 上观测到的流率（veh/h/ln）。
- 单车道排队长度（车辆数）: $q_{t,l}$
  - $q_{t,l}$ 为在时间步 $t$ 时车道 $l$ 上排队的车辆数。
- 对车道/车道组的饱和度与排队长度做加权平均（ $\sum w_{t,l}=1$ ； $w_{t,l}$  可按流量占比或重要性设置）：
  
$$
\bar{X}_t=\sum_l w_{t,l} X_{t,l}, \quad \bar{q}_t=\sum_l w_{t,l} q_{t,l}
$$

- 对时间窗口内 $T$ 个仿真步进行聚合计算（每个步长表示 1 分钟）：
  - `average_saturation` $=\dfrac{1}{T}\sum_{t=1}^{T}\bar{X}_t$
  - `average_cumulative_queue_length` $=\sum_{t=1}^{T}\bar{q}_t$（单位：veh⋅min）

### 不同模型的指标对比表（Phase）$^{*}$

| 模型 | 平均饱和度 | 平均累积排队长度 (veh⋅min) | 平均车通量（veh/5min） | 平均响应时间(s) |
|:---:|:---:|:---:|:---:|:---:|
| [`GPT-OSS-20B（thinking）`](https://huggingface.co/openai/gpt-oss-20b) | 0.380 | 14.088 | 77.910 | 6.768 |
| **DeepSignal-Phase-4B (thinking, Ours)** | 0.422 | 15.703 | **79.883** | 2.131 |
| [`Qwen3-30B-A3B`](https://huggingface.co/Qwen/Qwen3-VL-30B-A3B-Instruct) | 0.431 | 17.046 | 79.059 | 2.727 |
| [`Qwen3-4B`](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 0.466 | 57.699 | 75.712 | 1.994 |
| Max Pressure | 0.465 | 23.022 | 77.236 | ** |
| [`LightGPT-8B-Llama3`](https://huggingface.co/lightgpt/LightGPT-8B-Llama3) | 0.523 | 54.384 | 75.512 | 3.025*** |

`*`：每个仿真场景总时长为 60 min。我们先去除前 **5 min** 的 warm-up（预热）阶段，然后使用紧随其后的 **20 min**（即第 5–25 分钟）数据计算指标。之所以将评估窗口限制在 20 min 内，是因为在路网上仅控制单个路口时，周边路口排队可能在约 20+ min 后回溢到被控路口，从而导致仿真不稳定、指标不可靠。所有评估均在 **Mac Studio M3 Ultra** 上进行。  
`**`：Max Pressure 是一种信号配时优化的固定算法，并非大模型，因此指标统计中忽略其平均响应时间的计算；该指标仅针对利用大模型进行信号配时优化的场景。  
`***`：LightGPT-8B-Llama3 的平均响应时间仅在成功返回的样本上统计。LightGPT-8B-Llama3 支持 tool call，通常需要配合 [LLMTSCS](https://github.com/usail-hkust/LLMTSCS?tab=readme-ov-file) 所示的仿真平台和程序进行使用；在我们的仿真平台和场景下，它的响应成功率不高，导致表现有所下降。

**结论**：在所有 thinking 模型中，**DeepSignal-Phase-4B** 以仅 2.131s 的响应时间实现了最高的车通量（79.883 veh/5min）。GPT-OSS-20B 的饱和度最优（0.380）但响应时间更长（6.768s）。

![Phase 模型性能对比图](images/phase_model_comparison.png)

### CyclePlan 模型评估对比（300-900s）$^{**}$

我们在 SUMO 仿真平台中对 CyclePlan 模型进行闭环控制评估。模型在每个决策周期接收当前路口各相位的预测等待车辆数、预测饱和度以及最小/最大绿灯约束，并输出下一周期各相位的最终绿灯时长。仿真平台随后将该配时方案应用到 SUMO，并统计交通运行指标与模型执行指标。所有评估均在 **NVIDIA GeForce RTX 5090 GPU** 上进行。

该对比统一使用 `300-900s` 统计窗口，模型温度为 `0.2`，用于观察早期车辆等待表现、排队水平、车辆延误和响应速度。

本节额外使用目标路口平均等待时间指标：

- **目标路口平均等待时间**：经过目标路口相关车辆的真实平均等待时间，来自 SUMO `tripinfo` 车辆记录，单位秒，越低越好。

令 `V_target` 表示经过目标路口相关路段、在评估窗口内出发并完成行程的车辆集合。`w_i` 表示车辆 `i` 在 SUMO `tripinfo` 中记录的累计等待时间。

$$
\mathrm{TargetAWT}=\frac{\sum_{i \in \mathcal{V}_{target}} w_i}{|\mathcal{V}_{target}|}
$$

| 模型 | 温度 | 目标路口平均等待时间 (s) | 平均排队车辆数 | 每辆车平均延误 (s) | 平均响应时间 (s) |
|:---:|---:|---:|---:|---:|---:|
| **DeepSignal-CyclePlan-4B-V1.2 (Ours)** | 0.2 | **61.43** | **15.54** | **112.11** | 2.86 |
| DeepSignal-CyclePlan-4B-V1 (Ours) | 0.2 | 70.03 | 18.18 | 130.05 | **2.73** |
| Qwen3.6-27B | 0.2 | 67.48 | 16.13 | 112.95 | 12.75 |
| Qwen3.5-9B | 0.2 | 78.34 | 16.88 | 112.90 | 3.70 |
| Gemma3-12B-IT | 0.2 | 82.11 | 18.30 | 118.43 | 31.22 |
| Qwen3-4B | 0.2 | 98.10 | 19.93 | 129.70 | 19.16 |
| GPT-OSS-20B | 0.2 | 92.53 | 18.78 | 123.80 | 35.58 |

`**`：该表统一使用 `300-900s` 窗口。`目标路口平均等待时间`根据 SUMO `tripinfo` 中 `depart` 落在窗口内且完成行程的车辆统计；`平均排队车辆数`与`每辆车平均延误`用于补充反映窗口内拥堵水平与车辆延误。`平均响应时间`测试不限制思考链或最终回复的最大 token 数。

**结论**：在 `300-900s` 早期拥堵窗口中，**DeepSignal-CyclePlan-4B-V1.2** 在三项交通运行指标上均优于 V1。在所有评估模型中，V1.2 取得最低的目标路口平均等待时间（`61.43s`）、平均排队车辆数（`15.54`）和每辆车平均延误（`112.11s`），V1 的平均响应时间最低（`2.73s`）。

![CyclePlan 模型评估对比](images/cycleplan_model_comparison_v1_2_zh.png)

### CyclePlan 评估指标说明

对于 **CyclePlan 模型**的评估，我们使用以下额外指标：

- **平均排队车辆数**：所有相位和时间步长中排队等待车辆的平均数量。
- **每辆车平均延误**：每辆车在交叉口经历的平均延误时间（秒）。
- **平均响应时间**（s；仅大模型）：模型生成响应的平均时间。

## 某城市某交叉口大模型配时优化实际效果对比

本节展示**真实交叉口信控部署**中，大模型信号控制（图中标记为Current）和基线策略（经交管部门优化后的固定信号配时方案, 图中标记为Yesterday）在同一交叉口，不同两天（2025-12-25 和 2025-12-24）的同时段（14:10:05-17:17:00）进行信控控制的实际效果对比。用于可视化的数据来自 CCTV 交通摄像头录像经计算机识别得到的数字。

### 指标计算方法（实际部署）

该拥堵指数从**相位—路口—分钟—时间累积**四个层次逐级构建，核心定义如下：

1) **相位层面的拥堵得分**  
设一个交叉口包含 $P$ 个信号相位。令 $q_p(t)$ 表示采样时刻 $t$ 下，相位 $p$ 的单位时间内实际车辆数（或放行车辆数）。相位 $p$ 的理论通行能力 $C_p$ 由历史观测估计：

$$
C_p = \max_{t \in \mathcal{T}_{\text{hist}}} q_p(t)
$$

相位 $p$ 在时刻 $t$ 的瞬时拥堵得分为：

$$
s_p(t) = \min \left( 100 \cdot \frac{q_p(t)}{C_p}, 100 \right)
$$

2) **路口层面的瞬时拥堵得分**

$$
S(t) = \frac{1}{P} \sum_{p=1}^{P} s_p(t)
$$

3) **分钟尺度拥堵指数**（同一分钟可能有多次采样）  
设第 $m$ 分钟内共有 $N_m$ 个有效采样时刻 $t_1,\dots,t_{N_m}$：

$$
\bar{S}(m) =
\begin{cases}
\frac{1}{N_m} \sum_{i=1}^{N_m} S(t_i), & N_m > 0, \\
0, & N_m = 0.
\end{cases}
$$

4) **累积拥堵指数**（从起始参考时刻到第 $T$ 分钟）

$$
CI(T) = \sum_{m=1}^{T} \bar{S}(m)
$$

### 可视化对比
实时拥堵指数时间序列对比：
![Congestion Index Time-series Comparison](images/congestion_index_timeseries_comparison.gif)

累计拥堵指数对比：
![Cumulative Congestion Index Comparison](images/congestion_index_cumulative_comparison_zh.png)

相较于交通部门优化后的固定配时信号控制，我们的 **DeepSignal** 用于真实交叉口信号控制时，累积拥堵指数**下降了21%**。

## 某真实交叉口基于大模型信号配时优化UI界面展示

![TSC_real_world_zh.gif](images/TSC_real_world_zh.gif)
左下角为DeepSignal根据实时交通状态和历史交通数据，优化的信号配时周期方案，包括每个相位的绿灯时长。

应监管要求，交叉口摄像头实时采集画面(在UI界面中间)已做保护处理。

完整视频展示请跳转至[Bilibili](https://www.bilibili.com/video/BV1ej69BkEG2/)。

## 模型文件（GGUF）与本地推理

如果你需要 GGUF 文件用于本地推理（`llama.cpp` / LM Studio），可参考 Hugging Face 模型卡的说明。

### DeepSignal-Phase-4B-V1

GGUF 版本：**F16**（全精度）和 **Q4_K_M**（量化）。

示例（llama.cpp）：

```bash
llama-cli -m DeepSignal-Phase-4B_V1.F16.gguf -p "你是一位交通管理专家。你可以运用你的交通常识知识来解决交通信号控制任务。
根据给定的交通场景和状态，预测下一个信号相位及其持续时间。
你必须直接回答，格式必须是：下一个信号相位：{数字}，持续时间：{秒数}秒
其中数字是相位索引（从0开始），秒数是持续时间（通常在20-90秒之间）。"
```

### DeepSignal-CyclePlan-4B-V1

CyclePlan 模型同样提供 GGUF 格式，包含 **F16**（全精度）和 **Q4_K_M**（量化）两个版本，可在 Hugging Face 模型库获取。

示例（llama.cpp）：

```bash
llama-cli -m DeepSignal-CyclePlan-4B_V1.Q4_K_M.gguf \
  -p '你是交通信号配时优化专家。
请认真分析预测得到的下个周期各个相位的交通状态，给出下个周期的配时方案，并给出你的推理过程。
将推理过程放在 <start_working_out> 和 <end_working_out> 之间。
然后，将你的最终方案放在 <SOLUTION> 和 </SOLUTION> 之间。

【cycle_predict_input_json】{
  "prediction": {
    "as_of": "2026-02-22T10:00:00",
    "phase_waits": [
      {"phase_id": 0, "pred_saturation": 0.8, "min_green": 20, "max_green": 60, "capacity": 100},
      {"phase_id": 1, "pred_saturation": 0.5, "min_green": 15, "max_green": 45, "capacity": 80}
    ]
  }
}【/cycle_predict_input_json】

任务(必须完成):
主要基于 prediction.phase_waits 的 pred_saturation(已计算),在满足硬约束前提下输出下一周期各相位最终绿灯时间 final(单位:秒)。'
```

### DeepSignal-CyclePlan-4B-V1.2

DeepSignal-CyclePlan-4B-V1.2 的 GGUF 文件通过 Hugging Face 分发。下载仓库名与文件名暂时保留原 `V2` 标识，以保持下载兼容：

```bash
huggingface-cli download AIMS2025/DeepSignal-CyclePlan-4B-V2 \
  DeepSignal-CyclePlan-4B-V2-F16.gguf \
  --local-dir .
```

示例（llama.cpp）：

```bash
llama-cli -m DeepSignal-CyclePlan-4B-V2-F16.gguf \
  --ctx-size 4096 \
  --temp 0.2 \
  --n-predict 2048 \
  -p '你是交通信号配时优化专家。
【cycle_predict_input_json】{
  "prediction": {
    "as_of": "2026-04-27 00:02:27",
    "phase_waits": [
      {"phase_id": 1, "pred_wait": 0.4, "pred_saturation": 0.0083, "min_green": 50, "max_green": 80, "capacity": 48},
      {"phase_id": 2, "pred_wait": 1.0, "pred_saturation": 0.0250, "min_green": 20, "max_green": 45, "capacity": 40}
    ]
  }
}【/cycle_predict_input_json】

任务（必须完成）：
基于 prediction.phase_waits 的 pred_saturation，在满足全部硬约束前提下，输出下一周期各相位最终绿灯时间 final（单位：秒）。

输入字段说明：
- prediction.phase_waits[*].min_green / max_green：绿灯时长上下限，单位秒。
- prediction.phase_waits[*].pred_wait：预测等待车辆数。
- prediction.phase_waits[*].pred_saturation：预测饱和度（pred_wait / capacity）。
- prediction.phase_waits[*].capacity：相位容量，仅供参考。

硬约束（必须满足）：
1) 相位顺序固定：严格按 prediction.phase_waits 的顺序考虑并输出；不可跳相、不可重排。
2) 每相位约束：final 必须满足 prediction.phase_waits[*].min_green <= final <= prediction.phase_waits[*].max_green。
3) final 必须为整数秒。

输出要求（必须严格遵守）：
1) 必须先输出 <start_working_out>...</end_working_out>，其中只写思考分析过程，不要输出最终 JSON。
2) 随后输出 <SOLUTION>...</SOLUTION>；<SOLUTION> 内只允许最终 JSON，不允许其它文本。
3) JSON 顶层必须是对象(dict)，键为相位ID的字符串，值为整数秒。'
```

## 环境配置

### SUMO 安装

1. 从 SUMO 官网下载并安装：<https://sumo.dlr.de/docs/Downloads.php>
2. 设置 `SUMO_HOME`（示例）：
   - Linux/Mac：`export SUMO_HOME="/usr/local/share/sumo"`
   - Mac（示例）：`export SUMO_HOME="/Users/<you>/sumo/bin"`

### Python 依赖（uv）

```bash
pip install uv
uv venv
source .venv/bin/activate
uv sync
```

## 评估流程

评估在 SUMO 仿真中进行，并将指标以 CSV 形式记录到 `results/` 目录。

### 启动 MCP Server + SUMO 仿真

```bash
source .venv/bin/activate
export SUMO_HOME="/Users/leida/Cline/sumo"
uv run python api_server/mcp_server/mcp_server.py
```

### 查看/选择场景与信号灯（TL IDs）

```bash
# 列出 ./scenarios 下可用场景
uv run python api_server/mcp_server/mcp_server.py --list-scenarios

# 列出某个场景里可选的信号灯（TL IDs）
uv run python api_server/mcp_server/mcp_server.py --scenario Doerpfeldstr_all_modes --list-tl-ids

# 切换到某个场景（自动选择目录下的 .sumocfg）
uv run python api_server/mcp_server/mcp_server.py --scenario Doerpfeldstr_all_modes

# 显式指定 .sumocfg（当目录里有多个 .sumocfg 时推荐）
uv run python api_server/mcp_server/mcp_server.py --sumocfg scenarios/Doerpfeldstr_all_modes/all_modes.sumocfg

# 可选：指定路口 TL ID、禁用 GUI、禁用后台自动优化
uv run python api_server/mcp_server/mcp_server.py --scenario Doerpfeldstr_all_modes --tl-id J54 --nogui --no-auto-optimize
```

### 评估输出

- 指标 CSV 示例：`results/intersection_metrics_*.csv`
- 对比分析 Notebook：`traffic_control_comparison.ipynb`
- 上方柱状图文件：
  - `images/avg_saturation_comparison.png`
  - `images/avg_queue_length_comparison.png`
  - `images/avg_congestion_index_comparison.png`


## 引用

如在研究中使用本项目，请引用：

```bibtex
@software{deepsignal_traffic_2025,
  title   = {DeepSignal (Traffic): LLM-based Traffic Signal Control with SUMO + MCP},
  author  = {AIMS Laboratory},
  year    = {2025},
  url     = {https://github.com/AIMSLaboratory/DeepSignal}
}
```

## 许可

本项目采用 Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0) 许可协议。
严格禁止任何商业用途。
