# 万极工作台 · 37 款独立工具

把创作、发布、客户交付和日常办公中的高频任务，拆成可以单独运行的浏览器工具。每款工具的界面、样式和逻辑都在一个 HTML 文件里。

[下载整套工具](https://github.com/Aiysae/vantage-workbench-tools/archive/refs/heads/main.zip)　·　[查看许可](LICENSE)

解压后双击根目录的 <code>index.html</code>，可以按用途搜索。也可以只取对应工具目录里的 <code>index.html</code>，在本机浏览器直接打开。无需安装依赖、登录或配置 API 密钥。

## 从三件常见的事开始

- **比较作品表现**　打开[发布复盘](tools/review/index.html)，在同一账号下切换 24 小时与 7 天的观察期。可以粘贴自己的数据或导入 CSV。
- **找出改稿差异**　把原稿和修订稿贴进[稿件版本对照](tools/compare/index.html)，选择「只看改动」。
- **给视频留修改意见**　用[成片预览](tools/shelf/index.html)打开本机视频，播放到要修改的位置，点击「取当前时间」，写下意见后导出 SRT 字幕或表格。

## 版本与数据

这些是从万极工作台分拆的独立轻量版。发布复盘、经营试算和稿件对照沿用了工作台中的计算或比对逻辑。依赖桌面程序、公司数据或外部服务的入口按对应任务改写，使用本地文件、手动输入和浏览器功能。公开版不连接企业后台，也不代发内容、自动抓取平台数据或调用付费模型。

打开时显示演示数据。试用自己的资料前，先清空示例或选择替换。输入的内容保留在当前页面中，关闭前请导出。带「导入 / 导出」的工具支持使用本工具导出的 JSON 继续编辑。表格工具也可在「导入表格」里使用 UTF-8 的 CSV 或制表符分列文本。媒体清单保留文件名与编辑信息，重新打开时需再次选择本机素材。

建议使用较新版本的桌面浏览器。播放、离线语音、目录选择和 PPTX 正文提取取决于设备与浏览器支持。合同、金额和内容检查工具只按录入的规则与文本计算或匹配，作出决定前请回看原件。

## 工具目录

### 日常办公

| 工具 | 能做什么 |
| --- | --- |
| [经营试算](tools/advisor/index.html) | 试算不同增资条件下的持股比例和投后估值。 |
| [万极助手](tools/helper/index.html) | 从会议记录提取行动项、人员与日期。 |
| [今日事务](tools/tasks/index.html) | 给任务定日期和优先级，按进度逐项完成。 |
| [票据整理](tools/expenses/index.html) | 检查票号重复和缺失，按类别汇总报销金额。 |
| [合同条款对照](tools/contract/index.html) | 从合同中定位交付、付款和验收等条款。 |

### 内容创作

| 工具 | 能做什么 |
| --- | --- |
| [稿件版本对照](tools/compare/index.html) | 逐段比对两稿，高亮新增、删减与改写。 |
| [选题优先级](tools/choose/index.html) | 按需求、素材和制作成本给备选题打分。 |
| [口播精修](tools/spoken/index.html) | 收起口头重复，划分停顿，估算朗读时长。 |
| [创作工作台](tools/writing/index.html) | 从开场、案例写到结论，保存不同版本。 |
| [选题发现](tools/collect/index.html) | 把素材标题按关键词聚类，找出高频话题。 |
| [采集管理](tools/manage/index.html) | 批量整理来源链接，去重并标记采集进度。 |
| [原稿检查](tools/manuscript/index.html) | 圈出过长句子、重复段落和未替换的占位符。 |
| [改稿经验库](tools/learn/index.html) | 记录每一处修改、原因和采用结果。 |

### 制作与发布

| 工具 | 能做什么 |
| --- | --- |
| [发布复盘](tools/review/index.html) | 对比同一观察期的播放、互动和转粉表现。 |
| [公众号排版](tools/wechat/index.html) | 把文稿排成图文，复制带样式的正文。 |
| [视频与素材](tools/make/index.html) | 给镜头绑定本地素材，编排时长并导出分镜。 |
| [成片预览](tools/shelf/index.html) | 播放本地成片，按时间码标记修改意见。 |
| [制作进度](tools/edit-queue/index.html) | 让选题在写稿、拍摄、剪辑和交付之间流转。 |
| [后台任务记录](tools/jobs/index.html) | 按任务日志归类失败原因，生成重试清单。 |
| [作品表现](tools/history/index.html) | 按时间和账号追踪播放与阅读变化。 |
| [配音试听](tools/breeze/index.html) | 选择浏览器音色，调节语速并分段试听。 |

### 客户与交付

| 工具 | 能做什么 |
| --- | --- |
| [品牌渗透率](tools/geo-penetration/index.html) | 把各模型的回答按问题分组，统计品牌提及率。 |
| [未来七天](tools/outlook/index.html) | 把交付节点排进一周日历，单列逾期事项。 |
| [收支台账](tools/finance/index.html) | 按月份、科目汇总流水，检查收支平衡。 |
| [应收回款](tools/payments/index.html) | 根据已收和到期日列出逾期与本周应收。 |
| [客户群服务](tools/client-care/index.html) | 整理客户问题、服务人、答复与下次跟进。 |
| [合同与回款](tools/client-ledger/index.html) | 按合同归集分笔回款，核算未收余额。 |
| [内容交付](tools/client-delivery/index.html) | 把稿件版本、验收状态和修改意见对上项目。 |
| [商机雷达](tools/radar/index.html) | 按关键词和截止时间筛出值得跟进的线索。 |
| [政策监控](tools/policy/index.html) | 跟踪通知、申报期限和材料准备进度。 |
| [客户经营](tools/geo/index.html) | 把客户阶段、需求与下一步跟进放在一起。 |
| [客户反馈](tools/geo-feedback/index.html) | 把反馈按紧急程度和处理状态归档。 |
| [品牌内容诊断](tools/geo-diagnosis/index.html) | 检查品牌、产品、客户问题与来源证据是否齐全。 |

### 资料与素材

| 工具 | 能做什么 |
| --- | --- |
| [文件地图](tools/map/index.html) | 按目录、类型和大小定位本机文件。 |
| [企业知识检索](tools/knowledge/index.html) | 在本机资料里找相关段落，显示文件和原文行号。 |
| [演示文稿检索](tools/ppt/index.html) | 按文件名和幻灯片正文检索，定位到具体页。 |
| [素材投放](tools/inbox/index.html) | 为本机图片和视频生成可筛选的缩略图目录。 |

## 开源许可

[MIT](LICENSE) · Vantage 万极
