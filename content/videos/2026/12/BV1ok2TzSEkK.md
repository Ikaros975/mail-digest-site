# 见客户，我的目标是一句话都不说

## 一句话概括
技术创始人见客户，最高境界是一句话不说，让客户说痛点

## 核心内容

**背景：从“悲惨的童年”到pandas诞生**

嘉宾是pandas的第二作者和第二大贡献者，后来连续创业两次，第一家公司被收购，第二家做数据基础设施。他自述做开源和创业的动力源于一段“悲惨的童年”：2006到2009/2010年间，他在一家对冲基金做数据工作，技术栈是Excel、SQL Server和Java。每天写Java代码跑FTP下载数据，CSV格式不统一（今天CSV明天TSV），数据加载进SQL Server做质量管理，再抽到Excel模板里用嵌入的VBA script跑data checks，完了还要把表格转成HTML——因为MD想在BlackBerry屏幕上看到，错过一个pixel就立刻收到“table miss format”的投诉。这段经历让他“特别想让大家都不要经历这么痛苦的流程”。他的室友兼同事West（一位first principles thinker）评估了MATLAB、R、Python后选择用Python搭建，最初是内部库，花了约六个月说服公司开源（金融界非常protective，认为一切都是secret sauce），契机是两人前后脚离职——不开源就没人支持，最终公司同意。嘉宾的总结：他们当时想的是“我们想要什么样的User experience”，然后选了一个适合搭建该体验的语言，完全没想到pandas后来会变成generalized data analytics工具。

**核心观点一：团队之后，杠杆比产出重要**

第一次创业（做cloud BI公司，从纽约搬到旧金山，融了C轮）时他做CTO，focus在个人产出，想以身作则带团队。他很快发现坑很大：没有想清策略的高产出无济于事，方向走反了产出高反而更harmful；如果不在team alignment上足够投入，大家不能往同一方向走。第二次创业做CEO后他调整了认知：两个人时产出最重要，有团队后“更重要的是杠杆”——花一个小时让团队找到alignment，比自己去写code或谈一个客户更有意义。alignment体现在聚焦什么客户、什么行业、怎么谈value proposition、product方向、哪些放开源哪些是enterprise feature。因为要做thick high innovation的data infrastructure，必须招最好的工程师（懂一些ML又对此有兴趣），所以团队是distributed的（湾区、纽约、美国各地），没有条件培养应届生，只能招senior、适应remote、自我驱动的员工——因此必须下放decision making power，让大家有agency和autonomy，否则这些人不会留下。他同时指出agency只是necessary but not sufficient condition，真正吸引顶级人才的是颠覆行业的机会（比如颠覆一个底层数据格式standard）和足够大的vision。

**核心观点二：技术创始人见客户的五个坑**

坑一：跟客户谈technical insight，“Nobody cares”。坑二：光知道痛点不够，还得知道“用什么样的语言去描述他们的痛点”，否则即使讲到了痛点对方也听不懂。坑三（记忆最深的）：他一开始觉得“我的技术特别牛逼，我很快讲出来你听懂了肯定会买”，结果“客户完全没有兴趣”。他的转变是：目标是introduction之后“如果我能够一句话都不说的话，那我的discovery就非常成功”，必须让客户一直说他的痛点、想解决的问题——十个痛点里哪些有budget、哪些high priority、哪些解决了他能拿到promotion，“才是go to market这种early conversation的关键”。他承认这不是natural skill，对first time technical founder是“非常痛苦的lesson”。坑四：technical founder容易先做一堆东西再出去展示，而最好的方法是“拿一个PowerPoint就能谈下来客户或者是至少是一个pilot”。他每天找潜在客户（自动驾驶、media entertainment、推荐系统）聊痛点、聊愿意为什么花钱、什么必须in house自己做，用这些来inform roadmap、shape narrative，narrative是continuous process、不停在变。坑五：先有business case再推技术——哪怕做底层的东西看不到immediate business value，也要有清晰的“how does this connect to money in the long run”。

**案例：DNC（民主党全国委员会）**

第一次创业时他们不太注重go to market，后来才focus enterprise。有个有意思的enterprise客户是DNC的data science team：2014年下半年已在准备2016年大选，当时还没有COVID（原话如此），他们一开始想用Tableau。DNC的问题是：华盛顿DC有centralized data science team，每个州有当地团队，想用data science team做一堆dashboards publish出去，各州团队基本不是data scientist但能drill down到自己州的数据，用数据化管理优化各州决策。嘉宾当时想“把DNC拿下来，再去找RNC，我们就是两个党唯一能达成共识的选项”，但为时已晚——公司已在被收购流程里。后续：这个团队最后用他们的分析决定不去Pennsylvania、Michigan和Wisconsin；嘉宾另一个在DNC雇的第三方consulting公司的朋友也自己做分析、认为必须去，但“意见没有太大”，所以“the real history坑了是data scientist”——他借此调侃“广大的data science朋友们，这个是history in the making”。（此案例印证了要点：go to market意识来得太晚会错失机会。）

**核心观点三：创业成功=修复速度比发售速度快一点**

他说硅谷有一些“为了创业而创业”的人，大可不必——在大厂工作远比出来创业舒服（从收入角度肯定是的）。但即便“看准了机会”出来创业，还是有很多坑、不停犯错误、不停修复，“基本上这个创业成功的过程就是你修复的速度比发售的速度稍微快一点点就够了”。第二家公司成功的另一个判断（为什么被收购）：他们早期就认为数据量越来越大，BI应该建立在客户现有数仓之上，而不是把数据抽出来建一个自己的data frame，所以当收购方来谈时觉得“that's the future，BI will be part of the data warehouse”。

**核心观点四：创始人要做不忙碌的决策者**

他坦白第二家公司开始时“只要有一秒钟闲下来，我都觉得我应该去写代码”，但growth stage公司更重要的是founder的strategic决策，要转变心态去识别哪些事对公司最有impact——即使不是天生会的、擅长的。他甚至现在很注重睡眠，因为“when every decision a founder makes, especially strategic ones, are really important and long term impacting”，必须保证能做出好决策；之前“每天睡四个小时，多喝一杯咖啡”的认知完全变了。他预测AI时代数据基础设施会再次更新（90年代是information digitalization→work ko/IBM/塞贝斯；internet→MongoDB/JSON；cloud & data science→Snowflake、Databricks），AI对数据的data type、size、workload冲击完全不同，是成为data infrastructure公司标杆的大机会。结尾他建议：AI确实有bubble成分，但长远看还是early days，改变世界的能力已经在那，值得继续投入。

## 记忆锚点
【一句话不说】“我的目标是introduction之后一句话都不说” —— 技术创始人见客户的最高境界是让客户独自说痛点，用他的语言connect。
【杠杆战胜产出】“两个人时产出最重要，有团队后杠杆更重要” —— 花一小时对齐团队胜过自己写代码或谈客户。
【修复快过发售】“创业成功就是你修复的速度比发售的速度稍微快一点点” —— 创业是持续踩坑+修复的速度竞赛。
【PowerPoint谈客户】“拿一个PowerPoint就能谈下来客户或至少一个pilot” —— 别先造产品再找客户，先有business case。
【悲惨的童年】从VBA+BlackBerry表格投诉换来pandas —— 让所有人不再经历痛苦流程的初心，做出generalized工具。

## 关键要点

- **高产出可能是harmful**
  - **原文引用**：「很多时候是在没有想清策略的情况下有高产出，其实是那个无济于事的，甚至说你如果方向走反了的话，你产出高其实是更harmful的。」
  - **案例还原**：第一次创业他作为CTO以个人产出和effort带动团队，结果很快发现方向、strategy、团队培养上的投入不足才是更大的坑；他很快做了adjustment。
  - **解读**：创始人/管理者要从“我干得好”切换到“团队往哪走”，否则越勤奋越浪费。

- **先有business case，再推技术**
  - **原文引用**：「必须要先有一个business case，然后再往后面推怎么去做这个技术……how does this connect to money in the long run。」
  - **案例还原**：作为technical founder，他和合伙人事先约定：很多事必须说得清长期变现路径才做；否则会陷入“为了写很多code而去写code”的shipping陷阱——这也正是第二次创业刻意避免的坑。
  - **解读**：技术团队的roadmap评审，应把“长期如何赚钱”作为第一页。

- **让客户说，而不是你讲技术**
  - **原文引用**：「我很快发现客户完全没有兴趣……如果我能够一句话都不说的话，那我的这个discovery就非常成功，我必须要让客户一直在那说他的痛点是什么。」
  - **案例还原**：早期他逢客户就讲技术多牛，结果对方无感；后来他改成先听，从自动驾驶、media entertainment、推荐系统客户那里每天聊痛点，了解哪些有budget、哪些high priority、哪些关系到promotion，用这些shape narrative。
  - **解读**：售前/discovery 的本质是需求探测，不是技术布道；销售话术要为客户的语言服务。

- **通过角色代入理解客户**
  - **原文引用**：「当时我在Tube的时候，我带领engineering团队跟很多vendor打过交道，确实我当时有不同的priority，如果不是我top three的话，我不一定愿意花时间去了解新的东西。」
  - **案例还原**：他反思自己曾把客户不买归结为“客户什么都不懂/太抠/太固执”，后来换位到自己当年对vendor的态度才理解客户的priority排序；这是“非常非常重要的learning”。
  - **解读**：客户访谈/竞品分析的底层能力是换位，而非逻辑论证。

- **对齐是规模化团队的前提**
  - **原文引用**：「只要有一个团队之后，更重要的是杠杆……花一个小时的时间去把这个团队能够找到alignment。」
  - **案例还原**：第二家公司因要做thick high innovation的数据基础设施，必须跨地域招senior、自我驱动的工程师，于是把decision making power下放、给agency/autonomy；同时用共同的机会（颠覆数据格式standard）和vision吸引人，避免“大家不知道在干嘛”。
  - **解读**：远程/分布式团队的管理，先定对齐框架，再谈授权。

- **BI应长在数仓之上**
  - **原文引用**：「我们当时就会觉得越往后面看，大家要分析的数据量越来越大……BI的方向完全是应该建立在客户现有的数仓之上，而不是把数据抽出来建立一个data frame。」
  - **案例还原**：这一判断与他们被收购时收购方观点吻合（“that's the future，BI will be part of the data warehouse”），而DNC案例则暴露了他们早期go to market意识不足、已经进入收购流程才想拓客户。
  - **解读**：技术架构判断也是一种市场定位判断，越早对齐越能变现。

## 三大职业视角洞察

### ① 市场调研 & 用户研究
嘉宾的discovery方法可直接复用：先听、少说，目标是一句话不说、让客户说满；调研要问出“十个痛点里哪些有budget、哪些没budget、哪些high priority、哪些解决他能拿promotion”——这就是痛点优先级的漏斗，比泛化的需求列表更有商业价值。他揭示的调研坑：把客户不买单归因于“不懂/抠/固执”，实则是自己没有做角色代入——他回忆自己作为技术负责人对vendor的态度就是优先级不在top three就不花时间了解。竞品分析上，DNC案例给出另一启发：数据科学团队的结论（不去Pennsylvania、Michigan、Wisconsin）与另一方的独立分析（必须去）冲突，最终“意见没有太大”的一方赢了历史——调研结论必须绑到决策链条和决策者上，否则只是自嗨。narrative不是一次性成品，而是continuous process，随客户访谈不断evolve。

### ② 品牌推广 & 营销
核心方法论是“用客户的语言描述客户的痛点”：技术洞察再厉害，“Nobody cares”，只有知道他们的语言才能connect，否则即使讲到痛点对方也听不懂。推广路径上，他反复强调“拿一个PowerPoint就能谈下来客户或至少一个pilot”——先讲价值、后谈产品，这与传统“先做demo再推广”的顺序相反。品牌资产层面，pandas的开源路径是绝佳案例：内部库→说服公司开源→离职时以“不开源就不支持”为杠杆推动开源→最终社区贡献的feature远超当初开源流失的价值，公司成为明智决策的受益者。启示是：开源/社区本身可以是品牌与人才的入口（吸引顶级工程师的是“颠覆底层standard”的机会）。此外，他用一个表情包（`import pandas as pd`再套回归“不会了”）来玩梗传播，说明技术品牌的内容营销可以用圈层黑话撬动共鸣。

### ③ 电商运营
严格说本视频不涉及电商，但可迁移的运营逻辑有三：第一，“修复速度比发售速度快一点”——对上新/迭代节奏的启发是快速试错与响应速度优先于完美。第二，团队alignment的清单（聚焦什么客户、什么行业、怎么谈value proposition、product方向、哪些开源哪些enterprise feature）几乎就是一份渠道与产品分层策略：免费/开源做漏斗上层，enterprise做变现层。第三，DNC案例中的结构是典型的分层用户旅程：中央团队生产dashboard、各州团队（非专业用户）下钻到本地数据看自己的州——对应到电商就是总部策略数据→区域/一线运营自助看板，让非数据岗也能用数据做本地决策。此外他提到，早期go to market不注重、在收购流程中才想拓客户，是典型的错过增长窗口，提醒运营要有渠道拓展的前置规划。

### ④ 智能硬件 PM（AI时代新定义）
本视频无智能硬件内容，此节仅给可类比的旁证：嘉宾从“个人产出”到“杠杆/对齐”的转变，对硬件PM的类比意义是AI可以代做产出型工作（写代码、出图、初步分析），但策略对齐、优先级判断、跨团队decision framework仍需PM亲自设计（下文为解读）。他明确说AI确实有bubble成分但长期仍是early days、改变世界的能量已存在，对应到硬件产品的AI功能设计：不要过早追风，但也不能以“太晚了”为借口不投入（他用06年左右就做AI仍持续至今、问题仍没解决完的例子支撑）。真正的边界在于：AI时代数据基础设施会被重构（data type/size/workload完全不同），对硬件端意味着数据采集与存储架构可能重塑——这是PM需要提前架构的。以上均为推论，视频未提供硬件案例。

## 精彩原句摘录
- 「我的目标是introduction之后，如果我能够一句话都不说的话，那我的这个discovery就非常成功。」（中段）——给所有做客户对接的人一把尺子：你说了多少，决定了你听不到多少。
- 「你产出高其实是更harmful的。」（中段）——纠正“努力=有效”的幻觉，方向错误时勤快是负资产。
- 「创业成功的过程，就是你修复的速度比发售的速度稍微快一点点就够了。」（中段）——把创业从“一次做对”还原为“修复竞赛”，降低对完美的执念。
- 「Nobody cares. You have to understand what their pain points are……你得知道用什么样的语言去描述他们的痛点，你才能真正的跟他们connect。」（中段）——技术创始人最容易忽略的沟通解码。

## 适合人群
技术背景创始人、想做或正在做B2B SaaS/数据基础设施的早期创业者，以及在开源社区、go to market转型、从IC到管理者之间挣扎的工程师。想学会“如何从技术自嗨切换到客户说痛点”，并理解pandas开源始末、DNC案例与两次创业踩坑的人，这28分钟值得完整看。