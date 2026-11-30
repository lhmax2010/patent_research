# 第二轮证据日志、首公开记录与私有存放

查询和核验日期为 **2026-11-29 PST（America/Los_Angeles）**，部分源以 2026-11-30 UTC 记录。搜索命中数是工具返回的可见条目，批次有重复。实际专利号核对使用公开原文，状态镜像与法律登记分开。**NOT_VERIFIED** 表示不能据当前材料核实。报告新内容仅放本地，联网请求的资料是已公开产品、专利、平台文档或公开仓库元数据。

## 第一轮材料与公开时间

| 来源记录 | 已核证据 | 边界 |
|---|---|---|
| `0ec52f987d42f31e8cfec004a25ab1722ac46537` | GitHub `activity` 返回 `branch_creation`，`refs/heads/main`，**2026-11-30 06:46:53 UTC／2026-11-29 22:46:53 PST**。分支起点只有 17 字节 README，没有第一轮 11 份报告。 | 证明仓库初始内容和分支。早于后续研究公开。 [初始提交](https://github.com/lhmax2010/patent_research/commit/0ec52f987d42f31e8cfec004a25ab1722ac46537) |
| `6b4d6be31b3fba09624adf8021edfd62f412e098` | GitHub `activity` 返回 `push`，before 为初始提交，after 为该提交，`refs/heads/main`，**2026-11-30 06:49:30 UTC／2026-11-29 22:49:30 PST**。上轮查询及本轮查询均显示 public。提交 API 与树内容确认新增 11 份；上轮实际推送工具返回成功并按 Git blob 核对。Git commit 的 author/committer 字段为 06:51:44 UTC／22:51:44 PST。 | 采用服务器活动时间作为本仓库所涉**最早可核公开推送**。字段存在约 2 分 14 秒差，Git 对象时间不替代活动时间；其时钟差原因未证实。首次被访问、索引、其它渠道存在更早公开与否 **NOT_VERIFIED**。无需推导未公开期间。 [提交](https://github.com/lhmax2010/patent_research/commit/6b4d6be31b3fba09624adf8021edfd62f412e098) · [活动 API](https://api.github.com/repos/lhmax2010/patent_research/activity?per_page=30) |
| API 路径及失败尝试 | GitHub 连接工具的 repo、commit、tree 能取回，活动事件路径被连接工具限制；公开网页工具未取回。只读 HTTPS 直连的 repo `events` 返回 200 和空数组，`activity` 返回 200 且有 2 条活动（创建、推送），按 ref、before/after 校对。 | 空 events 不是没有公开，事件接口的选择和保留窗口不同。访问本次资料没有产生仓库写入。 |
| 公开内容清点 | `00/02/06/07/08/09` 含候选机制、实验或推荐。尤其 `02/09` 已描述 A 的版本、可撤回准备与确认，B 的拒绝与恢复，E 的会话撤销、处理权威终态和重放保护（B 在 `02`）。`01/03/04/05/10` 为产品、现有技术和证据日志。 | 不能假定换文案或藏到私有会删除旧公开。谁贡献了什么、是否更早交底／提交申请、原公开对任一拟保护特征的法律影响由产权负责人确认。 [已公开文件树](https://github.com/lhmax2010/patent_research/tree/6b4d6be31b3fba09624adf8021edfd62f412e098/patent_research) |

逐文件读过第一轮 00–10。00/09 用于比对排序；01 的 SKU、官方证据与推断本轮收缩为 A/B/E；02/07 的用户故事改成强基线并加事件顺序；03/04 按指定专利和续案追踪，补第一轮未取回的康佳文本；05 复核时机和反馈论文；06 重新给决定；08 只继承待测资源门槛；10 复核数据库障碍。原始文件用本地内容哈希校对，原目录未写。所有新项为单独工作文档。

### 处置与私有方案

- 工作将第二轮新材料保留在本机器独立目录 `patent_research_round2/`，仅当前用户有目录访问权限（0700），报告文件为 0600，目录内无 git 元数据/remote。本轮未向外部仓库、连接器或其它账号上传报告。文件权限只能限制常规本机访问，企业备份、管理员访问、设备加密和外部同步策略需由组织确认。
- 需要多人协作时，将新的版本控制独立放在产权负责人批准的企业私有仓库或加密文档工作区，统一限制最小授权、审计、二次分享和发布权限。从本地目录开始用新的私有历史，先验证可见性和邀请名单再导入。公共仓库历史、设置、删除和后续公开由产权负责人决策；先保全公开提交链接、两种时间戳、文件哈希及节选位置作为证据。
- 中国专利法第二十四条例外、EPC 第55条例外和美国 35 USC 102(b)(1) 的披露例外条件不同。普通 GitHub 公开不可直接假定适用任何宽限。美国也要核披露来源和时间。产权负责人应尽快核查申请日、地域和披露范围；仅更改仓库可见性不能据此证明过去未公开。 [CN 专利法](https://www.cnipa.gov.cn/art/2020/11/23/art_97_155167.html) · [EPC 第55条](https://www.epo.org/en/legal/epc/2020/a55.html) · [USPTO MPEP 2153](https://www.uspto.gov/web/offices/pac/mpep/s2153.html)

## 专利文本、版本和登记

| 数据源或链 | 实际核对范围 | 结论或失败边界 |
|---|---|---|
| 中国 CNIPA | 检索 `pss-system.cponline.cnipa.gov.cn/conventionalSearch` 网页与 HTTPS 均 412。公开公告 `epub.cnipa.gov.cn` 超时或 TLS 握手超时。 | **NOT_VERIFIED** 年费、无效与当前登记。中文公开授权来自逐公开号原文，康佳 B/权1–4 直读成功，其 A/B 日期有著录。 [CNIPA 检索](https://pss-system.cponline.cnipa.gov.cn/conventionalSearch) · [康佳 B](https://patents.google.com/patent/CN102404639B/zh) |
| 美国 USPTO | Patent Center 深链（AT&T 17/724,858）无法访问，Public Search 前台仅应用壳；ODP 对应公共请求返回 401；维持费页（US9332411）、三条官方印刷 PDF 试访问返回 403。 | **NOT_VERIFIED** 当前授权、费用、在审修改、案卷与登记。公开授权版本和申请权项读镜像，明确“状态线索”。 [Patent Center](https://patentcenter.uspto.gov/) · [Public Search](https://ppubs.uspto.gov/pubwebapp/) · [ODP](https://data.uspto.gov/) |
| 欧洲 EPO | Register 用 EP20807225、EP17740542、正确的 EP13169844 均不能完成登记（HTTPS 403）。Publication Server 成功 200并读取正式 PDF 首部。 | **官方授予已核** EP4049150B1（2026-04-22）、EP3628126B1（2025-07-30）、EP2669854B1（2023-07-12）。**NOT_VERIFIED** 存续、异议、国家生效及 Unitary Patent／UPC 事项。 [4049150 B](https://data.epo.org/publication-server/rest/v1.2/publication-dates/20260422/patents/EP4049150NWB1/document.pdf) · [3628126 B](https://data.epo.org/publication-server/rest/v1.2/publication-dates/20250730/patents/EP3628126NWB1/document.pdf) · [2669854 B](https://data.epo.org/publication-server/rest/v1.2/publication-dates/20230712/patents/EP2669854NWB1/document.pdf) |
| WIPO | 网页工具对 PATENTSCOPE 入口返回 403。HTTPS 读入口及三个具体深链（WO2019177585、WO2019005122、WO2021081489）返回 200，但可读页面未提供能独立确认个案的著录、权项或国家阶段数据。 | **NOT_VERIFIED** 官方国际检索、登记和各国阶段。可凭镜像核公开版本及交叉链接。 [PATENTSCOPE](https://patentscope.wipo.int/search/en/search.jsf) |
| A 五件及母案 | 按号查 B 版 CN113573145、CN102404639、EP4049150、US11567788 与 A1 US20220248104。另读 AT&T US20210219025A1／US11343584B2、Netflix US11741930B2／US12094443B2、Meta US20220279051A1／US20250119480A1。 | 原文／独立项已核；著录关系和申请状态来自镜像，EP B1 公报另官方核验。康佳 B 全文补齐，A1 的放弃不能外推母案。 |
| B 四件 | CN103460769B、US7444383B2、US9332411B2、US20250379934A1。核公开版本、主要独立项及相关从属项。 | 美国第一件期限/费用、第二件有效和 NVIDIA 在审均为镜像线索。后者审查中修改未核。CN 独立列举触发事件，US9332411 的 TV 内容在分发系统的从属权16。 |
| E 四件及分支 | US9100694B1、US12088424B2、US9450904B2、US9973588B2。按母续并看家电、受众、访客三条 Adeia 链；Apple 多设备管理与避免冗余两不同链；Dropbox 对底层事件行动从属限制。 | US11082383B2、US12316595B2、US11797934B2 等第一轮不完整公开号均取到授权文本。EP3628126B1 与 EP2669854B1 官方公报可查。其他未穷尽远端继续申请、国家阶段和最新登记，见 [逐项表](03_patent_conflicts_claim_chart.md)。 |

实际读取手段为 Google Patents 页面查询和 `Claims`、`Family Applications` 定位，再用只读 HTTPS 解析完整原文。专利题录提取两批定向打开 34 加 17 件（包含同族版本、相关范围和筛除件），**不代表新增 51 个家族**。每件最相近独立项按权项号引用，无用文献未带入结论。可见搜索查询批次如下。

| 批次 | 重要查询／表达式 | 返回条目或证据 |
|---|---|---|
| A 专利 | `"CN102404639B" "权利要求" 智能电视预约在线视频`、`"CN102404639" "四川" OR "青岛" OR "深圳" 预约 在线视频`、`"EP4049150B1" site:data.epo.org OR site:register.epo.org`、`"US20220248104" "Abandoned" "US20210219025"` | 3 个可见条目，随后逐号打开公报与家族。 |
| B 专利 | `"CN103460769B" 法律状态 2025 2026 CNIPA`、`"US7444383B2" "US9332411B2" USPTO maintenance patent`、`"US20250379934A1" status application NVIDIA`、`notification dismiss user preferences learned action adaptive interactive notification "ignore" telemetry patent` | 17 个可见条目，原文以逐号访问为准。 |
| E 专利 | `"US11797934B2" avoiding a redundant display notification claims Apple`、`"US11082383B2" "line of sight" claim patent`、`"US12316595B2" notification patent claims Adeia`、`"US12088424B2" "US20250193042A1" status Adeia` | 12 个可见条目，逐件看有效公开和文本版本。 |
| A 产品 | `site:support.roku.com save list notify available streaming Roku OS UK United States model watchlist`、`site:roku.com/blog/os-25 Save List available stream watch upcoming notifications`、`site:support.google.com/googletv watchlist save movies where to watch app availability subscription Google TV Streamer` | 18 条。Google TV Streamer 及 Roku OS 25 官方页面，Netflix Remind Me 官方支持另核。该功能推送到指定设备账户仍实机未核。 |
| B 产品 | `site:samsung.com support Game Bar Game Mode S95F automatic HDMI Samsung 2025`、`site:tcl.com 75C855 ALLM Game Master TCL specifications`、`site:samsung.com 2025 AI auto game mode Samsung Game Bar setup notification Game Bar`、`site:support.google.com/android adaptive notifications ignore dismiss Android notification cooldown adaptive ranking` | 16 条。Samsung 地区说明及 TCL 出货型号规格，Pixel 仅作近邻。 |
| E 产品 | `site:amazon.com Set Up Picture-in-Picture on Fire TV Ring doorbell Fire TV Cube 3rd generation automatic notification`、`site:samsung.com SmartThings Ring Doorbell Pro Samsung QLED privacy notification TV support`、`site:support.apple.com Apple TV 4K doorbell notification change Home notification tvOS`、`site:ring.com Ring Modes mark event as read acknowledge motion event notifications device app` | 18 条。补 Amazon 与 Apple 设备组合的检索 17 条。按 Samsung UK 官方说明区分早期固件停止集成，Fire TV 精确 SKU、Apple 目标固件配置仍真机待查。个别地区 Apple 支持页过缓存失败或 “find” 未匹配。 |
| 接口 | `site:developer.samsung.com smarttv Application Multitasking visibilitychange AVPlay onstreamcompleted TVWindow TVAudioControl detect HDMI Tizen privilege`、`site:developer.samsung.com smarttv ProductAPI InputDevice TVInputDevice HDMI event display source privilege television`、`site:developer.samsung.com smarttv AVPlay getStreamingProperty DRM ondrmevent getCurrentStreamInfo Samsung`；补 `Smart TV in-app purchase Samsung Checkout subscription entitlement third-party account deep link appcontrol` | 初批 12 条，后两批 16/18 条，直接核官方 API 枚举、回调和权限级别。无产品方接口许可或真机验证。 |
| 学术 | 以 `"Push or Delay? Decomposing Smartphone Notification Response Behaviour"`、`"Reachable but not receptive" interruptibility notification response Turner`、`notification ignored unseen Coco Deep Personalization` 补查；直接访问 Attelia 2015、Mehrotra CHI 2016、Horvitz ICMI 2003、Pro-Memory 2611.05731v1 与 Coco 2611.13457v1 | 对照论文批 19 条，额外 A/提醒搜索批 17 条。用作者稿、发布页及 arXiv 指定版本。已现的论文与专利概念不等于电视已经部署或逐项覆盖。 |
| 公开影响和审查框架 | `site:cnipa.gov.cn 中华人民共和国专利法 第二十四条 不丧失新颖性 六个月 专利法`、`site:epo.org EPC Article 54 55 non prejudicial disclosures repository grace period European patent`、`site:uspto.gov MPEP 2153 35 U.S.C. 102 b 1 inventor disclosures one year`、`site:wipo.int grace period patent disclosure PCT public disclosure national phase` | 18 条。正文采用 CNIPA、EPO 和 USPTO 官方文本，按证据作负责人预警。 |

未进行消费者录像、合成事件回放或板上测试。下阶段必须实测的事项包括 A 只读权益和路由接口、强基线差值，B 曝光与反向恢复，E OEM 合成层及权威业务协议。当前判断随上述证据、正式登记和产权负责人确认更新。
