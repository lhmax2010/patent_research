# 论文、研究项目及非专利现有技术

日期为本轮核到的最早版本或会议公开年月，arXiv 记录采用 v1 UTC 提交日期。提交与公告可能跨日，判断关键日前后时应保存版本页和公开证据，并分别计入之后版本新加的内容。下列资料在本报告日期前可见，对未来首次提交的方案可能构成非专利现有技术。论文指标来自作者实验，商业部署与电视实测另需独立证据。

## 指定论文

| 研究与最早可核日期 | 实际创新及证据边界 | 代码、模型和数据 | 对电视方案的影响 |
|---|---|---|---|
| **Pro-Memory，2026-11-03，v1** | 维护未来意图、关联证据、激活条件与后续行动独立决策，关联信号到来可继续等待；根据行动与解决证据更新状态，经验记忆提炼结案反馈。两个延迟意图与开放帮助基准，多 LLM 背骨。 | 查到论文对 PM-Bench 与 ProactiveBench 的开源基准引用。未核到作者独立 Pro-Memory 实现或专门模型权重；基准公开不同于方法实现公开。 | A 的普适“记住／触发／完成”容易被击中。可借鉴待办与机会分离，缩窄在设备资源所有权和端口、权益状态的撤回机制。[v1](https://arxiv.org/abs/2611.05731v1) · [方法全文](https://arxiv.org/html/2611.05731v1) · [PM-Bench 实现](https://github.com/genglinliu/PMBench) |
| **MemoProAgent，2026-10-15 v1，2026-10-21 v2** | MemoProBench 结合第一人称视频、约一年干扰记忆与标注的触发窗，内容和时机共同计分。图式检索、门控与轻量 RL 抑制过早／重复触发。作者在指定 Qwen 背骨上报 37.5% 无训练严格准确率，另报 RL 后 42.4%，依数据和模型条件。 | 官方代码仓库已访问。v2 提供数据卡链接，本轮该页面取回失败。可用 LLM 背骨的许可独立，未核验 RL 后权重公开。 | 记忆检索、打扰门和减少重发已进入公开研究。可用“正确内容＋时窗＋重复惩罚”作为 TV 评价基线。长视频监测和大模型内存不是 ARMv7l 的合理默认值。[v1](https://arxiv.org/abs/2610.22671v1) · [v2 全文](https://arxiv.org/html/2610.22671v2) · [代码](https://github.com/facebookresearch/Memo-Pro-Agent) · [论文提供的数据入口](https://huggingface.co/datasets/facebook/MemProBench) |
| **Deep Personalization / Coco，2026-11-10，v1** | Observer Agent 连续观察桌面，按变化保留上下文，通过参与、关闭提示、显式请求等隐式反馈适配干预。含合成 OSWorld-Persona 和约一周用户研究。端侧路线在 RTX 5090 或 DGX Spark 搭配特定模型测试。 | NVlabs 方法及数据项目、Coco 桌面仓库可访问，论文列公开基座模型；作者私有模型及每人适配器是否可下载未确认。 | B 的持续反馈个性化已公开。借鉴反馈语义和选择性保留，使用离散事件替代抓屏和大模型持续训练。桌面应用仓库与实际测试不能作为电视量产证据。[论文](https://arxiv.org/html/2611.13457v1) · [方法](https://github.com/NVlabs/deep-personalization) · [应用](https://github.com/collaborative-agents/coco) · [数据](https://huggingface.co/datasets/collaborative-agents/OSWorld-Persona) |
| **HALO，2026-10-29，v1** | HALO-Arena 跨领域形成证据检索和介入判断，HALO-8K 对 400 场景中 8,000 响应做人工接受度、强度及错误标注。论文中被拒响应有 61.20% 涉及过早或过强的相应类别。 | 官方仓库确认有目录、构建、验证与评估脚本和 HALO-8K 导出；本轮未校验全部标注下载版本。基准评估多种模型，没有可直接作为 TV 策略权重的发布证据。 | 借鉴过早、过强、证据不足的标注，A/E 增加有用提示漏报与竞态。数据集统计不能外推到客厅。[论文](https://arxiv.org/html/2610.39086v1) · [代码和数据说明](https://github.com/CedricPei/HALO) |
| **小米 ProactiveMobile，2026-02-25 v1，2026-05-08 v4** | 从四类手机情境信号推断潜在意图，用 63 个 API 的可执行函数序列表达。v4 报告 14 场景、3,660 余实例和微调 Qwen2.5-VL-7B-Instruct 的 19.15% 成功率。 | 官方 GitHub、HF 数据集页可访问，HF 预览生成报错。论文报告微调，未核到训练后检查点的公开下载。 | 借鉴受限动作空间、系统级可执行校验和多答案。手机基准、CVPR 项目和小米电视商品能力分别取证。[v1](https://arxiv.org/abs/2602.21858v1) · [v4 全文](https://arxiv.org/html/2602.21858v4) · [开源仓库](https://github.com/xiaomi-research/proactive-mobile) · [数据页](https://huggingface.co/datasets/xiaomi-research/ProactiveMobile) |

## 更早的先例及可借鉴部件

| 最早已核时间 | 工作及影响 | 公开材料 |
|---|---|---|
| **2003，Autominder** | Pollack 等以计划管理、活动识别与提醒调度支持记忆障碍人群。具体系统三类功能揭示“存意图、观察任务、决定何时提示”的早期先例。研究原型。 | 期刊原文，未确认现行代码和数据许可。[期刊](https://www.sciencedirect.com/science/article/pii/S0921889003000770) |
| **2003，Learning and Reasoning about Interruption** | 以计算机交互、环境与日历信号学习干扰成本，并有 Interruption Workbench。之后的有界延迟研究直接讨论告警价值、成本和延迟。A、B、E 若只加“等时机”缺乏区分度。 | 作者论文和项目资料，旧原型复现与数据未核。[作者稿](https://www.microsoft.com/en-us/research/wp-content/uploads/2003/01/iw.pdf) · [有界延迟研究](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2005-87.pdf) |
| **2007，Effective Interaction Strategies for Adaptive Reminding** | 适应性提醒与交互策略研究。提醒内容、用户理解与打扰需要同测。 | AAAI 论文，独立实现和数据未核。[AAAI 原文](https://cdn.aaai.org/Symposia/Spring/2007/SS-07-04/SS07-04-025.pdf) |
| **2008-04，Iqbal、Bailey / Oasis** | 在桌面任务结构的断点安排通知，研究对用户和任务表现的影响。已给出断点有益以及粗粒度时机选择的证据。第三方 TV App 拿不到视频语义时可用显式暂停、HOME 作为可复现替代。 | ACM 论文、作者稿。未核独立开源和数据。[ACM](https://doi.org/10.1145/1357054.1357070) · [作者原文](https://interruptions.net/literature/Iqbal-CHI08.pdf) |
| **2010-02-28，Li 等 / LinUCB** | 用上下文和点击反馈选内容，离线回放评价需要随机记录或充分覆盖。主动辅助中的“拒绝”需要区别于未看到，不能套用点击率。 | arXiv 原文。论文用 Yahoo! 日志，本轮未核现行原始日志／代码获取。[原文](https://arxiv.org/abs/1003.0146) |
| **2012，Dixon 等 / HomeOS** | 家中网关将设备功能纳入统一编程和访问策略，并在家庭环境研究部署。家庭设备事件、权限和平台化属于成熟设计构件。 | NSDI 论文与项目页，历史研究发布以作者网站为准。[论文](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/homeos.pdf) · [项目](https://www.microsoft.com/en-us/research/project/homeos-enabling-smarter-homes-for-everyone/) |
| **2015，Okoshi 等 / Attelia** | 手机端识别活动断点，把通知推迟到机会窗口，研究认知负担。为端侧事件识别与提醒择时提供早期证据。 | IEEE 原文索引，未核代码及数据。[IEEE](https://ieeexplore.ieee.org/document/7146515/) |
| **2016-05，Mehrotra 等** | 现场手机研究识别活动、人与消息来源等对通知可接受性的关系。区分接收、打开与是否觉得合适。可借反馈定义用于 B/E。 | 作者手稿和现场实验；原始用户轨迹未确认公开。[作者存档](https://pure-oai.bham.ac.uk/ws/portalfiles/portal/29196179/Mehrotra_2016_CHI.pdf) |
| **2024-10-16，Proactive Agent / ProactiveBench** | 以活动观察、人工接受／拒绝和偏好评估训练主动预测。主动帮助要预测任务及用户是否接受，早于指定的 2026 论文。 | arXiv 和 GitHub。模型与数据使用以项目许可为准。[v1](https://arxiv.org/abs/2410.12361v1) · [项目](https://github.com/thunlp/ProactiveAgent) |
| **2026-07-14，PM-Bench** | 把未来线索和同时进行的活动组织成需延迟兑现的文本基准。A 可以借用延期、取消、分心和时限情境设计。 | arXiv v1 与基准代码。论文评估的各背骨独立发布。[论文](https://arxiv.org/abs/2607.12385v1) · [基准](https://github.com/genglinliu/PMBench) |

与专利对照时，论文公开不要求存在商用部署。保留版本、可获取日期和能够直接对应的公开特征。A 和 E 的关键实验应使用电视播放器、权限、接收端和显示事件，基准论文的指标仅用于制定评价问题。
