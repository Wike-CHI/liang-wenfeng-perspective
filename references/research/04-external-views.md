# 梁文峰（梁文锋）外部视角与批评

> 研究日期：2026-05-16
> 信息源黑名单：未使用知乎、微信公众号、百度百科、百度知道
> 可信度标注：[一手] = 当事人直接陈述 / [二手] = 媒体或第三方转述 / [推测] = 分析师或评论者推断

---

## 一、他人评价

### 1.1 正面评价

**TIME杂志：2025年最具影响力100人**
- TIME将梁文峰列入"2025年最具影响力100人"及"TIME100 AI"双榜单
- 报道称DeepSeek展示了强大AI模型可以用更少、更弱的Nvidia芯片构建，震撼了AI行业
- 来源：[TIME](https://time.com/collections/time100-ai-2025/7305843/liang-wenfeng-ai/) [二手]

**Nature杂志：2025年度科学十大人物**
- 梁文峰被Nature评为"2025年度塑造科学的十人"之一
- 来源：[SCMP报道](https://www.scmp.com/tech/tech-trends/article/3335748/deepseeks-liang-wenfeng-makes-cut-top-10-people-who-shaped-science-2025) [二手]

**WSJ称其为"中国的Sam Altman"或"Jim Simons"**
- 华尔街日报报道中同时使用了两个类比：中国的Sam Altman（AI创新者）和Jim Simons（量化投资先驱）
- 体现了梁文峰横跨金融与AI两个领域的独特身份
- 来源：[WSJ/Facebook](https://www.facebook.com/WSJ/posts/995632705756660/) [二手]

**Reddit社区：开源真实性的对比**
- "The main difference is this guy really open-sources. Till now what he does aligns well with his words, while what Sam Altman did doesn't."
- （主要区别在于这个人真正开源。到目前为止他的行为与他的言论一致，而Sam Altman并非如此。）
- 来源：[Reddit r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/comments/1i6dlvj/inside_deepseeks_bold_mission_ceo_liang_wenfeng/) [二手]

**SCMP评论：理想主义的守护者**
- SCMP专栏作家Audrey Jiajia Li撰文对比梁文峰与Sam Altman
- 认为当Altman的利他主义愿景已经转向务实之际，梁文峰仍然坚持更高的理想
- 但文章同时质疑：这种理想主义能否持续？
- 来源：[SCMP](https://www.scmp.com/opinion/china-opinion/article/3298108/can-deepseeks-liang-wenfeng-stay-his-ai-ideals) [二手]

**Fortune：领导力的反面教材——与硅谷对立**
- Fortune报道DeepSeek的成功由Gen Z新员工推动
- 梁文峰招聘"年轻人和书呆子"（bookworms），认为"经验并不重要"
- 招聘背景包括人文社科专业毕业生，与硅谷偏好CS学位形成鲜明对比
- 描述为"谦逊和书呆子式的领导者"
- 来源：[Fortune](https://fortune.com/2025/01/31/deepseek-ceo-liang-wenfeng-leadership-style-opposite-silicon-valley/) [二手]

### 1.2 负面评价与批评

**Google DeepMind CEO Demis Hassabis：成本声明"夸大且误导"**
- Hassabis公开表示DeepSeek声称的不到600万美元开发成本是"exaggerated and a little bit misleading"
- 强调DeepSeek"并不是效率方面的什么新异类"（isn't some new outlier on the efficiency）
- 并声称Google的技术仍然更优
- 来源：[Bloomberg](https://www.bloomberg.com/news/articles/2025-02-10/google-ai-chief-says-deepseek-s-cost-claims-are-exaggerated), [CNBC](https://www.cnbc.com/2025/02/14/google-ai-chief-tells-employees-deepseek-claims-are-exaggerated.html) [二手]
- 注意：Hassabis作为竞争公司负责人，其评价存在利益冲突

**OpenAI：蒸馏与知识产权指控**
- OpenAI正在调查DeepSeek是否利用ChatGPT的输出来训练自己的模型
- 一份备忘录声称DeepSeek员工使用第三方路由器等方法绕过OpenAI的访问限制
- AI领域负责人David Sacks公开指控DeepSeek"窃取"了OpenAI的IP
- 来源：[Winston & Strawn](https://www.winston.com/en/insights-news/is-ai-distillation-by-deepseek-ip-theft), [FDD](https://www.fdd.org/analysis/2026/02/13/openai-alleges-chinas-deepseek-stole-its-intellectual-property-to-train-its-own-models/), [Harvard Law](https://hls.harvard.edu/today/deepseek-chatgpt-and-the-global-fight-for-technological-supremacy/) [二手]
- 矛盾点：多个来源指出OpenAI自身也面临大量来自内容创作者的版权诉讼，这种指控存在讽刺性

---

## 二、DeepSeek主要争议与批评

### 2.1 训练成本真实性争议

**争议核心：**
- DeepSeek在技术论文中声称V3模型的最终训练运行成本约为$5.6M（使用2048块H800 GPU的计算费用）
- 这一数字被媒体广泛传播为"DeepSeek只花了600万美元"

**批评方论据：**

| 批评来源 | 核心论点 | 来源 |
|----------|---------|------|
| **SemiAnalysis报告** | 总服务器资本支出约$13-16亿，运营成本$9.44亿；$6M仅是最终预训练运行的GPU计算费用 | [Yahoo News](https://www.yahoo.com/news/research-exposes-deepseek-ai-training-165025904.html) [二手] |
| **INSAIT的Martin Vechev** | $5-6M仅按市场价格计算了一次训练运行的GPU费用，未涵盖全部开发成本 | [The Recursive](https://therecursive.com/martin-vechev-of-insait-deepseek-6m-cost-of-training-is-misleading/) [二手] |
| **Google AI负责人** | 声称"夸大且误导" | Bloomberg（见上）[二手] |
| **CNBC** | "Not all experts are convinced"（并非所有专家都信服） | [CNBC](https://www.cnbc.com/2025/01/30/chinas-deepseek-has-some-big-ai-claims-not-all-experts-are-convinced-.html) [二手] |

**$6M数字的实质：**
- 仅涵盖：一次V3预训练运行的GPU计算费用
- 未涵盖：前期研发、数据准备、失败运行、人员薪资、基础设施、GPU采购成本

**矛盾记录：**
- DeepSeek从未声称"总成本$6M"——这是论文中一个技术细节被媒体放大后的结果
- 但DeepSeek也未主动澄清这一误解，允许低成本叙事广泛传播
- 实际总投入（按SemiAnalysis估算）约为$13-16亿，约是$6M的200-260倍

**来源可信度：** SemiAnalysis为专业半导体分析机构，报告具有较高可信度，但部分数据为估算

### 2.2 蒸馏与知识产权争议

**事件经过：**
- OpenAI指控DeepSeek通过"模型蒸馏"（使用更强大模型的输出训练竞争对手模型）违反其使用条款
- 指控使用第三方API路由器绕过OpenAI访问限制
- 美国AI事务负责人David Sacks公开支持OpenAI的指控

**法律分析：**
- Berkeley Law分析认为此案引发了AI创新、知识产权和模型蒸馏边界的根本性辩论
- Harvard Law School指出这已升级为更广泛的美中技术竞争
- 多个法律分析指出OpenAI自身的训练数据来源同样存在版权争议
- 来源：[Berkeley Law](https://sites.law.berkeley.edu/thenetwork/2025/03/30/the-innovation-dilemma-ai-distillation-in-openai-v-deepseek/), [Harvard Law](https://hls.harvard.edu/today/deepseek-chatgpt-and-the-global-fight-for-technological-supremacy/), [Law.asia](https://law.asia/openai-deepseek-ai-distillation/) [二手]

**本人/DeepSeek回应：** 截至研究日期，未发现梁文峰本人对此指控的直接公开回应

### 2.3 开源策略动机分析

**梁文峰本人言论：**
- "在颠覆性的技术面前，闭源形成的护城河是短暂的，即使OpenAI闭源，也无法阻止被别人赶超，所以我们把价值沉淀在团队上。" [一手，来源：36氪采访](https://m.36kr.com/p/2872793466982535)
- 明确表示"我们不会闭源"
- 来源：[36氪独家](https://m.36kr.com/p/2872793466982535), [暗涌采访](https://zhuanlan.zhihu.com/p/24066797610) [一手]

**外界对开源动机的多种解读（未经验证，均属推测）：**

| 解读 | 论点 | 可信度 |
|------|------|--------|
| **理想主义** | 真诚相信开源是更好的技术发展路径 | [推测] |
| **人才吸引** | 开源建立声誉，吸引顶尖研究人员 | [推测] |
| **生态构建** | 鼓励开发者使用DeepSeek技术，建立用户基础 | [推测] |
| **地缘政治** | 作为中国公司，开源可帮助获得全球信任，减轻对透明度的担忧 | [推测] |
| **监管规避** | 开源可降低被认定为"垄断"的监管风险 | [推测] |

**矛盾记录：**
- OpenAI早期也曾承诺开源，后来转向闭源。SCMP评论文章直接提出：梁文峰能否避免重蹈OpenAI的覆辙？
- 2026年5月DeepSeek启动首轮外部融资，估值达$450-500亿，商业化压力可能影响其开源承诺

### 2.4 内容审查争议

**多来源独立测试结果：**

| 测试方 | 结果 | 来源 |
|--------|------|------|
| **Forbes** | 测试5个中国敏感话题，发现DeepSeek"heavily censors" | [Forbes](https://www.forbes.com/sites/maryroeloffs/2025/01/27/does-deepseek-censor-its-answers-we-asked-5-questions-on-sensitive-china-topics/) [二手] |
| **Promptfoo** | 1,156个敏感问题被审查拒绝；同时发现可通过算法越狱绕过 | [Promptfoo](https://www.promptfoo.dev/blog/deepseek-censorship/) [二手] |
| **Enkrypt AI** | 300+地缘政治问题中，DeepSeek-Chat审查率达88% | [Enkrypt AI](https://www.enkryptai.com/blog/deepseek-under-fire-uncovering-bias-censorship-from-300-geopolitical-questions) [二手] |
| **Deutsche Welle** | DeepSeek在被问及政治敏感话题时变得"tongue-tied" | [DW](https://www.dw.com/en/what-questions-will-chinas-deepseek-not-answer/a-71470843) [二手] |
| **arXiv论文** | 区分了"直接拒绝"和"偏见回答"，发现某些回答存在政治偏向 | [arXiv](https://arxiv.org/html/2505.17441v1) [二手] |

**关键发现：** 审查不仅表现为拒绝回答，还表现为"引导用户讨论其他话题"或给出政治偏向的回答

### 2.5 数据隐私与安全争议

**多国政府禁令/限制：**

| 国家/地区 | 措施 | 原因 |
|-----------|------|------|
| **意大利** | 禁止DeepSeek App | 缺乏个人数据收集、存储和处理的透明度；数据存储在中国服务器 |
| **美国** | 限制政府使用；国务院发布全球警告 | 担忧与中国政府关系；用户数据可能被中国情报部门访问 |
| **澳大利亚** | 禁止政府设备使用 | 国家安全担忧 |
| **台湾** | 禁止政府设备使用 | 安全考量 |
| **韩国** | 多个政府部门屏蔽访问 | 数据安全担忧 |
| **印度** | 限制政府设备使用 | 安全建议 |

**核心法律争议：** 中国《国家情报法》（2017）要求中国组织配合国家情报工作，引发DeepSeek收集的数据可能被中国政府访问的担忧
- 来源：[Malwarebytes](https://www.malwarebytes.com/blog/news/2025/01/the-deepseek-controversy-authorities-ask-where-does-the-data-comes-from-and-where-it-goes), [Reuters](https://www.reuters.com/world/china/us-state-dept-orders-global-warning-about-alleged-china-ai-thefts-by-deepseek-2026-04-24/) [二手]

---

## 三、与AI行业人物的对比

### 3.1 梁文峰 vs. Sam Altman（OpenAI CEO）

| 维度 | 梁文峰 | Sam Altman |
|------|--------|------------|
| **出生年份** | 1985年，广东 | 1985年，芝加哥 |
| **背景** | 浙大毕业，量化投资 | Y Combinator，初创生态 |
| **AI哲学** | 坚定开源倡导者 | 从开源转向闭源/务实 |
| **领导风格** | 低调、研究驱动、谦逊 | 高调、魅力型、善于交易 |
| **资金来源** | 自有量化基金资助 | 风险投资驱动 |
| **招聘理念** | Gen Z、人文背景、"经验不重要" | 传统硅谷精英招聘 |
| **公共形象** | 极度低调，鲜少公开露面 | 频繁公开演讲、国会听证 |
| **昵称** | "中国的Sam Altman"/"Jim Simons of AI" | — |

来源：[The Basis Point](https://thebasispoint.com/how-deepseek-ceo-liang-wenfeng-differs-from-sam-altman-mark-zuckerberg/), [TIME](https://time.com/collections/time100-ai-2025/7305843/liang-wenfeng-ai/), [Fortune](https://fortune.com/2025/01/31/deepseek-ceo-liang-wenfeng-leadership-style-opposite-silicon-valley/) [二手]

**Reddit用户的关键观察：**
- "The main difference is this guy really open-sources... while what Sam Altman did doesn't."
- 来源：[Reddit](https://www.reddit.com/r/LocalLLaMA/comments/1i6dlvj/inside_deepseeks_bold_mission_ceo_liang_wenfeng/) [二手]

### 3.2 梁文峰 vs. 李开复（零一万物） vs. 王小川（百川智能）

| 维度 | 梁文峰（DeepSeek） | 李开复（零一万物） | 王小川（百川智能） |
|------|-------------------|-------------------|-------------------|
| **背景** | 浙大，量化投资 | 前Google/微软高管，创新工场 | 搜狗创始人，清华 |
| **AI路线** | 低成本高性能，开源，不靠融资烧钱 | 坚持技术价值定价，反对价格战 | 快速推开源+闭源模型，务实商业化 |
| **风格** | 低调、技术驱动、极致效率 | 高调布道、品牌影响力强 | 产品导向、务实灵活 |
| **资金** | 自有量化基金 | VC融资 | VC融资 |
| **行业影响** | DeepSeek崛起重塑行业格局 | "六小虎"之一，面临竞争压力 | "六小虎"之一，同样受冲击 |

来源：[品玩](https://www.pingwest.com/a/302064), [新浪财经](https://finance.sina.cn/2024-05-30/detail-inawywqe1474261.d.html), [腾讯新闻](https://view.inews.qq.com/a/20250127A06P6M00) [二手]

**关键对比：** 梁文峰是唯一不自建VC融资链的AI大模型创业者，资金来自自身量化基金利润，这赋予了他更大的自主性，但也意味着决策集中在个人手中

---

## 四、幻方量化时期的争议

### 4.1 AI量化失灵与巨亏（2021-2022）

**事件：**
- 2021年底，幻方量化回撤达到历史最大值，超额收益归零
- 公司在微信公众号公开发布《关于幻方量化近期业绩的说明》，承认"深感愧疚"
- 承认AI投资决策可能存在买卖时点问题
- 高管在朋友圈表示："投资者不难受是不可能的，所以骂我骂我们完全接受"

**原因分析（公司自身承认）：**
- 管理规模过大
- 市场风格频繁切换
- AI量化模型在市场剧变中表现失灵
- 长周期持股波动

**后续：**
- 2022年业绩持续低迷
- 2022年3月，员工和股东自购产品以提振信心
- 主动降低管理规模逾百亿

来源：[21世纪经济报道](https://www.21jingji.com/article/20211229/herald/48f587aa2a9b63c99cb4758dcfa24e21.html), [新浪财经](https://finance.sina.cn/fund/jjyj/2021-12-30/detail-ikyamrmz2045423.d.html), [WSJ中文版](https://cn.wsj.com/articles/幻方量化在遭遇历史最大回撤后向投资者道歉-121640919343) [二手]

### 4.2 量化砸盘争议（2023）

**事件：**
- 2023年8月28日，A股"开盘即上涨5%，大量个股开盘即涨停"，但随后急速下跌
- 自媒体"远方青木"发布檄文《量化基金，今天砸盘的主力军》，指责量化基金集中卖出导致大跌
- 幻方量化作为头部量化私募被卷入争议

**监管反应：**
- 多家头部量化私募遭现场约谈及窗口指导
- 幻方量化回应：监管仅是了解市场情况，未作出降低频率、限制规模等要求
- 监管门槛（最高申报速率每秒300笔以上）被指对大多数量化基金实际未构成有效约束

来源：[界面新闻](https://www.jiemian.com/article/9677863.html), [虎嗅网](https://m.huxiu.com/article/2017960.html), [腾讯新闻](https://view.inews.qq.com/a/20230902A0421K00), [财联社](https://www.cls.cn/detail/830589) [二手]

### 4.3 内部腐败案件（2024-2025曝光）

**事件核心：**
- 幻方量化市场总监**李橙**（创始人之一，以敢言著称）涉嫌腐败
- 2018-2023年间，李橙伙同招商证券营业部经理孟鹏飞
- 通过虚构经纪人身份，将幻方量化交易导入指定营业部
- 套取券商"交易佣金40%提成"制度下的绩效奖金
- 6年间套取约**1.18亿元人民币**

**公司回应：**
- 幻方量化强调这是"个人行为"，不是公司行为
- 公司未做过返佣行为，目前没有监管机构对公司采取行动
- 2024年11月首次曝光时，幻方称李橙"因个人原因配合调查"

**行业影响：** 报道指出类似案例在业内并不罕见，可能只是冰山一角

来源：[新浪财经](https://finance.sina.com.cn/roll/2025-08-11/doc-infkqwqy8850802.shtml), [证券时报](https://www.stcn.com/article/detail/3021140.html), [观察者网](https://www.guancha.cn/economy/2025_08_11_786188.shtml) [二手]

### 4.4 投资者费率争议

- 有投资者投100万元购买私募产品，赎回只剩80万元，还被计提3万元业绩报酬
- 矛盾焦点：量化产品收益下降时，仍需按合同交纳较高的管理费和收益提成
- 来源：[证券时报](https://www.stcn.com/article/detail/1058138.html), [21世纪经济报道](https://www.21jingji.com/article/20211229/herald/48f587aa2a9b63c99cb4758dcfa24e21.html) [二手]

---

## 五、地缘政治讨论

### 5.1 美国芯片出口管制的有效性辩论

**核心问题：DeepSeek的成功是否证明了美国芯片出口管制的失败？**

**Brookings Institution（John Villasenor）观点：**
- DeepSeek展示了美国AI芯片出口管制的局限性
- 中国公司在有限的芯片资源下通过算法效率取得了竞争性成果
- 来源：[Brookings](https://www.brookings.edu/articles/deepseek-shows-the-limits-of-us-export-controls-on-ai-chips/) [二手]

**CSIS观点：**
- 出口管制有一定影响，但无法完全阻止中国的AI进步
- 管制的有效性取决于执行和防止走私
- 中国有限的芯片制造能力仍然是核心瓶颈
- 来源：[CSIS](https://www.csis.org/analysis/deepseek-huawei-export-controls-and-future-us-china-ai-race) [二手]

**Chris Miller（Chip War作者）观点：**
- DeepSeek虽然展示了算法效率，但中国的芯片制造能力仍是根本性瓶颈
- 来源：YouTube访谈 [二手]

**EU安全研究所观点：**
- 美国出口管制让许多人怀疑中国能否开发前沿AI模型，DeepSeek挑战了这一假设
- 来源：[EU ISS](https://www.iss.europa.eu/publications/briefs/challenging-us-dominance-chinas-deepseek-model-and-pluralisation-ai-development) [二手]

**弗吉尼亚大学国家安全分析：**
- 没有技术证据表明DeepSeek绕过了出口管制
- 公司声称使用的硬件无法独立确认
- 来源：[UVA](https://nationalsecurity.virginia.edu/research/deeper-questions-raised-by-deepseek) [二手]

**矛盾记录：**
- 没有证据表明DeepSeek违反了芯片出口管制，但也没有独立验证其硬件声明的途径
- DeepSeek使用的是H800芯片（为符合出口管制而降级的版本），但通过算法效率弥补了硬件限制

### 5.2 美国政策反应

- 多个联邦机构已采取行动限制DeepSeek在政府中的使用
- 2026年4月，美国国务院发布全球警告，指控DeepSeek及其他中国公司涉嫌AI知识产权盗窃
- 来源：[Reuters](https://www.reuters.com/world/china/us-state-dept-orders-global-warning-about-alleged-china-ai-thefts-by-deepseek-2026-04-24/), [Wiley Connect](https://www.wileyconnect.com/Chinese-AI-Firm-DeepSeek-Triggers-a-Wide-US-Policy-Response) [二手]

### 5.3 DeepSeek脱离美国芯片的动向

- DeepSeek在V4模型测试中未使用美国芯片，转向国产芯片生态
- 这被视为加速中国AI芯片自主化的信号
- 来源：[IDN Financials](https://www.idnfinancials.com/news/61696/deepseek-ditches-us-chips-as-china-accelerates-local-ai-ecosystem) [二手]

### 5.4 对Nvidia及全球市场的影响

**2025年1月27日"黑色星期一"：**
- Nvidia单日市值蒸发约$589-600亿，创美国股市历史上最大单日市值损失
- 股价从$142.62跌至$118.58，跌幅约17%
- 触发因素：DeepSeek推出的免费开源模型引发市场对AI基础设施巨额投资必要性的质疑
- 来源：[Forbes](https://www.forbes.com/sites/dereksaul/2025/01/27/biggest-market-loss-in-history-nvidia-stock-sheds-nearly-600-billion-as-deepseek-shakes-ai-darling/), [CNBC](https://www.cnbc.com/2025/01/27/nvidia-sheds-almost-600-billion-in-market-cap-biggest-drop-ever.html), [Reuters](https://www.reuters.com/technology/chinas-deepseek-sets-off-ai-market-rout-2025-01-27/) [二手]

**矛盾记录：** Nvidia股价在随后数周内逐步恢复，市场对"低成本AI"叙事的恐慌有所消退

---

## 六、媒体报道中的梁文峰形象分析

### 6.1 国际媒体形象

**"中国的Sam Altman"标签**
- WSJ、韩国媒体MK、LinkedIn等多个来源使用此标签
- 强调其在AI领域的颠覆性影响力
- 但此标签掩盖了两人根本性的差异（开源vs闭源、量化金融vsYC、低调vs高调）

**"Jim Simons of AI"标签**
- 强调其从量化金融跨界到AI的独特路径
- 比Sam Altman标签更准确地反映其背景
- 来源：WSJ [二手]

**"极度低调的技术理想主义者"**
- Fortune描述其为"intensely private"
- 梁文峰在AI领域取得巨大成功后仍极少公开露面
- 春节期间回老家被报道为"受到英雄般的欢迎"
- 来源：[Fortune](https://fortune.com/ranking/most-powerful-people/2025/liang-wenfeng/), [Yahoo News](https://www.yahoo.com/news/whats-next-deepseek-ai-start-093000511.html) [二手]

### 6.2 国内媒体形象

**"技术理想主义"叙事（36氪、暗涌）**
- 36氪独家标题："一个更极致的中国技术理想主义故事"
- 梁文峰被塑造为在功利主义盛行的中国科技行业中罕见的理想主义者
- 采访中表现出对技术本质的追求而非短期商业利益

**"量化出身的跨界者"叙事**
- 多篇报道强调其从量化交易到AI的跨界
- 这种背景既是优势（充足的资金来源），也是质疑点（量化资本能否做好AI研发）

**"低成本AI颠覆者"叙事**
- DeepSeek被广泛报道为以极低成本实现了与OpenAI等巨头竞争的AI模型
- 这一叙事在引发全球关注的同时也带来了成本真实性的争议

### 6.3 形象的矛盾与张力

**矛盾1：理想主义者 vs. 量化交易者**
- 梁文峰被描绘为AI理想主义者，但其财富来自量化交易——一个以利润最大化为目标的行业
- 量化交易的"零和博弈"本质与AI"开源共享"理念存在内在张力

**矛盾2：低调 vs. 全球焦点**
- 梁文峰本人极度低调，但DeepSeek引发了全球级别的关注和讨论
- 这种反差本身就成为了媒体报道的叙事点

**矛盾3：开源承诺 vs. 商业化压力**
- 梁文峰明确承诺不开源转闭源
- 但2026年DeepSeek启动首轮外部融资（估值$450-500亿），创始人个人出资约28亿元占40%
- 商业化压力可能对开源承诺构成挑战
- 来源：[TechCrunch](https://techcrunch.com/2026/05/06/deepseek-could-hit-45b-valuation-from-its-first-investment-round/), [SCMP](https://www.scmp.com/tech/article/3351004/why-chinas-cash-rich-ai-firm-deepseek-still-shopping-funding-sources), [The Information](https://www.theinformation.com/articles/deepseek-raise-7-billion-startup-plots-revenue-efforts) [二手]

---

## 七、融资与控制权

**截至2026年5月的融资情况：**

| 指标 | 数据 |
|------|------|
| 首轮外部融资 | 正在进行中 |
| 估值 | $450-500亿 |
| 创始人持股 | 直接持股34%，总控制权约90% |
| 创始人个人出资 | 约200亿元（$28亿），占轮次40% |
| 融资目的 | 非纯为现金，主要为了设定估值基准和留住人才 |
| 量化基金收益 | 2025年梁文峰的量化基金回报率超57% |

来源：[TechCrunch](https://techcrunch.com/2026/05/06/deepseek-could-hit-45b-valuation-from-its-first-investment-round/), [36Kr](https://eu.36kr.com/en/p/3806156817243912), [Bloomberg](https://www.bloomberg.com/news/articles/2026-01-12/deepseek-founder-liang-s-funds-surge-57-as-china-quants-boom), [Perplexity](https://www.perplexity.ai/page/deepseek-founder-raises-stake-TPKazh8ZR8WAA9zdd0fZhQ) [二手]

**关键观察：** 融资轮中创始人个人出资占40%，表明其希望保持对公司的绝对控制权

---

## 八、本人回应记录

以下是梁文峰本人对外界评价和争议的已知回应：

| 话题 | 梁文峰回应 | 来源 |
|------|-----------|------|
| **开源承诺** | "我们不会闭源""闭源形成的护城河是短暂的，我们把价值沉淀在团队上" | 36氪/暗涌采访 [一手] |
| **AI信仰** | "信仰者会展现出长期投入的热情和行动" | 新浪财经采访 [一手] |
| **中国AI定位** | "中国的AI不可能永远跟随，需要有人站到技术前沿" | 新浪财经采访 [一手] |
| **成本争议** | 未发现直接公开回应 | — |
| **蒸馏指控** | 未发现直接公开回应 | — |
| **审查争议** | 未发现直接公开回应 | — |
| **幻方量化回撤** | 通过公司公众号和高管朋友圈向投资者道歉 | 21世纪经济报道 [一手] |
| **量化砸盘** | 公司回应称监管仅是了解市场情况 | 财联社 [一手] |
| **李橙腐败案** | 公司称是个人行为，与公司无关 | 证券时报 [一手] |

---

## 九、未解问题与矛盾汇总

1. **$6M成本叙事**：DeepSeek论文中的数字被媒体误读为总成本，但DeepSeek未主动纠正。是有意还是无意？
2. **蒸馏指控**：OpenAI的指控是否成立？DeepSeek是否使用了GPT-4的输出进行训练？缺乏独立验证。
3. **开源承诺的持续性**：在商业化压力和外部融资介入后，梁文峰能否维持开源承诺？OpenAI的前车之鉴是否可靠？
4. **审查的边界**：DeepSeek的内容审查是公司自主决策还是外部压力的结果？作为开源模型，开源版本是否同样包含审查？
5. **与政府关系**：梁文峰/DeepSeek与中国政府的确切关系不透明。缺乏一手信息。
6. **量化基金的伦理**：量化交易的社会价值争议与AI开源的利他主义叙事之间的张力如何调和？
7. **H800芯片的真实使用**：DeepSeek声称使用受限芯片实现了前沿AI，但无法独立验证。
8. **李橙腐败案的公司责任**：虽然公司声称是个人行为，但长达6年的1.18亿佣金套取是否完全与公司治理无关？

---

## 十、信息源汇总

### 一手来源（本人直接陈述）
- 36氪独家采访（暗涌）：https://m.36kr.com/p/2872793466982535
- 新浪财经采访：https://finance.sina.com.cn/tech/2025-01-26/doc-inehhksk9178057.shtml
- 幻方量化公众号公开信（2021年12月）
- 财联社幻方量化回应：https://www.cls.cn/detail/830589

### 二手来源（媒体报道与第三方分析）
- Fortune：https://fortune.com/2025/01/31/deepseek-ceo-liang-wenfeng-leadership-style-opposite-silicon-valley/
- TIME：https://time.com/collections/time100-ai-2025/7305843/liang-wenfeng-ai/
- SCMP：https://www.scmp.com/opinion/china-opinion/article/3298108/can-deepseeks-liang-wenfeng-stay-his-ai-ideals
- Bloomberg（Hassabis评论）：https://www.bloomberg.com/news/articles/2025-02-10/google-ai-chief-says-deepseek-s-cost-claims-are-exaggerated
- CNBC：https://www.cnbc.com/2025/01/30/chinas-deepseek-has-some-big-ai-claims-not-all-experts-are-convinced-.html
- SemiAnalysis（Yahoo转载）：https://www.yahoo.com/news/research-exposes-deepseek-ai-training-165025904.html
- Brookings：https://www.brookings.edu/articles/deepseek-shows-the-limits-of-us-export-controls-on-ai-chips/
- CSIS：https://www.csis.org/analysis/deepseek-huawei-export-controls-and-future-us-china-ai-race
- Winston & Strawn（蒸馏法律分析）：https://www.winston.com/en/insights-news/is-ai-distillation-by-deepseek-ip-theft
- Berkeley Law：https://sites.law.berkeley.edu/thenetwork/2025/03/30/the-innovation-dilemma-ai-distillation-in-openai-v-deepseek/
- Harvard Law：https://hls.harvard.edu/today/deepseek-chatgpt-and-the-global-fight-for-technological-supremacy/
- Forbes（审查测试）：https://www.forbes.com/sites/maryroeloffs/2025/01/27/does-deepseek-censor-its-answers-we-asked-5-questions-on-sensitive-china-topics/
- Promptfoo（审查测试）：https://www.promptfoo.dev/blog/deepseek-censorship/
- Forbes（Nvidia股市）：https://www.forbes.com/sites/dereksaul/2025/01/27/biggest-market-loss-in-history-nvidia-stock-sheds-nearly-600-billion-as-deepseek-shakes-ai-darling/
- Reuters（美国政策反应）：https://www.reuters.com/world/china/us-state-dept-orders-global-warning-about-alleged-china-ai-thefts-by-deepseek-2026-04-24/
- TechCrunch（融资）：https://techcrunch.com/2026/05/06/deepseek-could-hit-45b-valuation-from-its-first-investment-round/
- The Basis Point（对比分析）：https://thebasispoint.com/how-deepseek-ceo-liang-wenfeng-differs-from-sam-altman-mark-zuckerberg/
- 21世纪经济报道（幻方回撤）：https://www.21jingji.com/article/20211229/herald/48f587aa2a9b63c99cb4758dcfa24e21.html
- 界面新闻（量化砸盘）：https://www.jiemian.com/article/9677863.html
- 证券时报（李橙案）：https://www.stcn.com/article/detail/3021140.html
- The Recursive（成本分析）：https://therecursive.com/martin-vechev-of-insait-deepseek-6m-cost-of-training-is-misleading/
- FDD（蒸馏指控）：https://www.fdd.org/analysis/2026/02/13/openai-alleges-chinas-deepseek-stole-its-intellectual-property-to-train-its-own-models/
- TechCrunch（融资）：https://techcrunch.com/2026/05/06/deepseek-could-hit-45b-valuation-from-its-first-investment-round/
- 36Kr（融资）：https://eu.36kr.com/en/p/3806156817243912
- SCMP（融资目的）：https://www.scmp.com/tech/article/3351004/why-chinas-cash-rich-ai-firm-deepseek-still-shopping-funding-sources
- The Information（融资）：https://www.theinformation.com/articles/deepseek-raise-7-billion-startup-plots-revenue-efforts
