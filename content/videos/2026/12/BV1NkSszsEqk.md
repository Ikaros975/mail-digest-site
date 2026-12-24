# 现在入局AI晚了吗？和硅谷一线的华人创业者聊完，我觉得还早得很

## 一句话概括
数据格式不革命，AI训练就跑不快——一位硅谷数据基础设施创业者告诉你为什么现在入局还不晚。

## 核心内容

**背景：AI训练的真正瓶颈在数据层，不在模型层**

这期视频是UP主“课代表立正”与硅谷创业公司LanceDB的CEO舍长（N cofounder）的对话。舍长的履历本身就是一部数据工具演进史：他早年在纽约做quant，是pandas的第二贡献者，后来在TVTV（推测为某大厂）做机器学习与实验相关的工作，如今创办LanceDB，专注于为AI时代的研究者提供新的数据平台和开源数据格式。公司目前约50人，去年完成A轮融资，估值1.5亿美元，投资方包括DataBricks等。视频的核心论点是：**AI模型改进的下一步，将从模型架构转向数据质量、数据混合与数据管理**——而现有的数据格式（尤其是Parquet）在AI场景下已经“完全不够打”，这恰恰意味着巨大的创业和入局机会。

舍长将当前AI数据的痛点拆得很清楚：预训练数据天然是多模态的——有原始视频、网页抓取、图片，有元数据（采集时间、时间戳等events），有特征工程产出的特征（如视频抽帧后跑模型生成的文本描述），还有支撑数据策展（data curation）的搜索数据（场景描述、各种embedding）。这些数据分散在不同格式、不同存储系统中，研究者不得不花费大量时间在底层数据管道和系统连接上，而不是做高层次的实验。这就是LanceDB要解决的问题：把研究层面的问题与推理层面的问题剥离开来，让研究团队能高效地用research agents做实验循环。

**案例一：Parquet为什么在AI场景下不够用**

舍长详细解释了Parquet的局限性。Parquet是十多年前Clara（推测为Cloudera）、Twitter等大公司研发的列式存储格式，如今已是analytics和BI数据的行业标准，在顺序扫描（sequential scan）上非常快。但它有三大弱点：第一，不支持快速点查——如果你想从一百亿行的表里抽出能解决长尾问题的十条数据，Parquet必须遍历一遍才能找出来；第二，不能很好地兼容小的列和大的列，因为有row group的限制，所有不同的列必须在同一个row group里，调大row group size以兼容大列（如图片、视频）会导致读速度变慢，调小则无法高效顺序扫描；第三，在AI workload下，你既需要快速点查，又需要支持高效扫描，还要能处理从一到十亿行的各种定制场景，Parquet的架构无法同时满足。

舍长描述Lance format的差异：数据布局不同，Parquet的数据和offset是交错的（interleaved），做点查至少要读出一整个row group；Lance把offset分开存储，先读offsets，然后按range精确读取某行数据，基本是常数时间的随机访问查找，这在训练时做shuffling、做搜索的场景下非常重要。而且Lance去掉了row group的限制，通过两层数据演进（two-dimensional data evolution）和文件级元数据统计系统来对齐不同列的rows，每个文件可以有不同数量的chunks，chunks里行数可以不同。舍长说，Parquet如果要做这种核心架构改动，“做到这一点他就不是Parquet了”，而且Parquet不同语言有不同实现，已出现较严重的碎片化问题，底层核心改动会给社区带来巨大困惑。

**案例二：用Rust三周重写四个月C++代码**

Lance format最初用C++写了大约四个月，追求的是速度。到2023年初圣诞节时，舍长和cofounder决定“自己给自己送个礼物”，直接用Rust重写一遍——结果三个礼拜就重写了之前四五个月的C++代码。重写的第二个版本把row group限制去掉了，因为发现即使能快速点查，有row group还是不能有效兼容大和小不同的列。舍长说Rust有safety又有效率，开发效率和safety大了很多，performance一样，所以决定直接换Rust。这个案例说明：在数据基础设施这种核心系统上，语言和架构的选择本身就是产品竞争力的一部分。

**案例三：data curation中的“长尾搜索”难题**

舍长举了一个自动驾驶的例子说明搜索式数据策展的复杂性：你的模型把路边一个穿绿色雨衣的小孩误认成了树冠——你需要搜索找到这类长尾数据。这个搜索是retrieval问题，要同时检索embedding、文本、元数据和特征数据。在传统Parquet体系下，元数据放在Parquet里，你要做搜索就得遍历，速度很慢。LanceDB的平台可以支持search、geospatial search、time series filtering，而且因为你已经在这个table上花了精力，没必要再把一部分数据copy到别的系统（比如单独的vector database）里——舍长对vector DB的意见很直接：很多人把vector DB做成retrieval model的RAG的一部分，“明明是text，然后你再搞一堆vector，最后还要再map到text里面，很奇怪”，而且用单独的vector DB还增加了复杂度，要额外把embedding load进去、把结果接入原有数据或流程。

**案例四：research agent驱虫与“剥离infra logic from research logic”**

舍长描述了research lab的真实工作流痛点：研究者会对agent说“你去给我把这个table给驱虫一下”，agent能写出非常完美的Spark job，但不知道怎么去tune一个Spark cluster。这时候researcher必须自己去想“我的数据有多大、我的job长什么样、我的cluster需要多少个node、多少个CPU、多少RAM”，research velocity就会很慢。LanceDB的做法是把infra logic从research logic中剥离：research agent只需要写一个小的Python UDF，剩下的resilient distributed execution由平台来完成。舍长还提到一个更大的趋势：越来越多的researcher想通过agents做massively parallel的data experimentation——比如算perplexity score或spam score有100种不同方法，每种方法有参数要调、threshold要试，你可以让一个agent搞出十个甚至100个版本，算出来再做evaluation loop选一个。这时多个researcher、多个ID、多个variant带来的contention管理就很困难，而Iceberg的branching把所有branch metadata和main branch混在一起，无法做到metadata isolation，会有更多contention。Lance的table format支持incremental backfill（原有数据原有列不需要重写）和table branching的metadata isolation。

**商业模式的深度讨论：开源1.0、2.0、3.0与“连续打两个本垒打”**

舍长引用DataBricks CEO Ali的观点：作为一个founder，如果不开源也能做，就不要开源。他用棒球比喻：**作为开源公司，你得连续打两个本垒打——第一个是open source adoption的本垒打，第二个才是go-to-market monetization的本垒打，而且这两个本垒打需要的expertise和muscle完全不同**，不是线性增长，是super linear。LanceDB最终选择开源，原因有三：一是distribution，二是standardization，三是他和cofounder都有很久的开源经验，看到了很多坑能相对有效避免。他划分了开源商业化三代：1.0是软件包开源，卖support和private development；2.0是像Elastic、Redis那样卖周边的acceleration、security compliance、scale up——问题是**大厂可以过来直接把你的开源项目变成他们的服务**，最终出现Elasticsearch和OpenSearch这种fork；3.0是开源项目与monetization的东西分开，比如LangChain开源但付费的是downstream的LangSmith和observability。舍长给了一个判断分界线：**如果一个大厂把你的开源部分拿过去，能用现有资源三个月内复制你的服务，那你就不是3.0**。LanceDB目前资源大约一半一半投入开源和商业化，有专门的open source team。对于“为什么OpenAI等公司不都用你们的”这个问题，舍长说这是时间和maturity的问题，早期adopter群体中知名度很高，但mainstream adoption还需要做更多customer和community education，以及与Spark、Ray更深度的integration（如predicate push down），还有与enterprise catalog的integration——他们做了一个叫Lance Namespace的catalog spec，通过它接到所有不同的actual catalog service里，解决不同catalog系统的集成问题。对于“OpenAI说format很重要，大概率会用你们开源然后自己搞一个”的担忧，舍长的回答是：**对research来说最重要的是时间而不是monetary cost**——你要做data curation、要在十亿行表上做分布式索引创建和大吞吐量search，难道要雇一个专门做database的团队搭一套？这时间加团队加开发成本远远大于付他们的subscription。

**案例五：多模态与World Model的现状**

舍长从数据专家的角度评价多模态模型：现在的多模态并不是“非常native的多模态”，很多时候是把文件变成text然后在上面做各种东西，“看上去很厉害但没那么厉害”——像是recommendation system、deep neural network那样的厉害，但不是generative model那样的厉害。具体到图片生成，缺少的是“指哪儿打哪儿”的能力（他类比ChatGPT做text的能力）：Midjourney生成的图片非常漂亮，但steerability不强，不能做到你让它把某一部分改成你想要的，这限制了很多design、marketing的大众use case落地。他认为通过更多reinforcement learning post training，在特定场景下可以解决一部分问题。视频生成方面，模型不知道physical world，会出现穿帮——杯子这一帧在这边、下一帧飞到房间另一边——因为模型没有physics engine，没有physical understanding of the world；李飞飞、杨乐坤、NVIDIA都有team在做world model，方向是更好地支持机器人或需要对physical world有understanding的应用。world model有意思的地方在于“什么是world model”连定义都没有共识，是engineering plus research的problem：engineering是因为都是video data，大量数据加上simulation data，怎么有效管理和运用；research是架构和定义，最终会有一个industry consensus。

**结尾的vision与市场判断**

舍长认为LanceDB的TAM相当大：research lab和physical AI company加起来，training budget每年超过100多个billion——如果一个research lab愿意把training budget的1%用来提升research velocity两到三倍，“it's an easy tradeoff”。lab之外还有大量enterprise需要管理海量多模态数据——AI之前叫非结构化数据，每个enterprise都有海量PDF、slides、sales call，都需要从中提取intelligence；他举例企业会问“我们Microsoft SharePoint里有两个PB的数据怎么管理、怎么提取信息、怎么在上面做一个knowledge intelligence layer”。他判断三五年后enterprise data processing和serving都在AI那块的话，这个market比现有的data warehousing market（已是40个B的TAM）大很多。UP主追问“直接在视频里搜索”为什么YouTube做得慢、为什么技术上难，舍长解释：视频是time series，光用image model会丢失time信息；有些公司能直接生成video embedding但技术不成熟，短一点的视频可以，长的信息压缩太厉害；瓶颈在怎么向量化，而且“research好像大家之前完全没有想到这件事可以做”，现在慢慢有需求了，但这个领域还很早。舍长说他们不会出to C产品，聚焦enterprise data infrastructure，但非常欢迎新founder在LanceDB之上搭consumer app。视频下半集（未完整转录）聊创业故事，留下了一个金句：**创业成功的过程就是你修复的速度比发错速度稍微快一点点就够了**；以及销售方法论的转变——一开始以为“我的技术特别牛逼，花时间讲清楚你就会买”，结果客户完全没兴趣；后来目标是introduction之后“如果我能够一句话都不说的话，那我的discovery就非常成功”，必须让客户一直在说他的痛点，而且“technical inside nobody cares”，你得知道用什么样的语言描述他们的痛点才能connect。

## 记忆锚点

【两个本垒打】开源创业要连续打两个本垒打——adoption一个、monetization一个，用的肌肉完全不同 + 开源不是线性增长而是super linear，Founder若不必须开源就别开源。

【Parquet的row group铁笼】Parquet把所有列锁在同一个row group笼子里，大列小列不能共存 + AI场景需要同时快速点查和fast scan，row group限制让Parquet“完全不够打”。

【三周Rust换四个月C++】圣诞礼物是重写代码——三个礼拜Rust干完四五个月C++ + 数据基础设施里语言选择=产品竞争力，safety+效率+开发速度可以兼得。

【脱裤子放屁的vector DB】明明是text偏要搞vector再map回text + 单独vector DB增加复杂度，数据平台应该原生支持search而不是拷贝到另一系统。

【修复比发错快一点】创业成功=修复速度比犯错速度快一点点 + 修复速度略快于发错速度就够了，不需要完美。

## 关键要点

- **Parquet在AI场景下的结构性局限**
- **原文引用**：「在AI的数据的场景下，Parquet就完全不够打」「它的读取的速度是属于只能用在ANALYTICS，sequential scan的速度特别快，但是他的弱点一个是它不能支持快速检查」
- **案例还原**：视频中舍长用自动驾驶长尾搜索场景说明——模型把穿绿色雨衣的小孩误认成树冠，你需要从百亿行表中搜出这类数据。Parquet因为有row group限制，数据和offset交错存储，做点查至少要读一整个row group，且所有column必须锁在同一row group里，调大以兼容图片视频大列会导致读速度很慢，调小则无法高效扫描。结果就是 researcher 大量时间花在底层数据管道上，而非高层次实验。
- **解读**：所有做AI数据管道的团队都会撞上这道墙，理解局限本身就是产品机会。

- **Lance format的核心架构创新**
- **原文引用**：「data layout是不一样的，比如说Parquet的话，它的数据和offset是interleaved……Lance format它是分开来了，先读出offsets，然后你知道exact by range读某一类某一行的数据」「我们把row groups给取掉了」
- **案例还原**：舍长描述团队最初用C++写了四个月，2023年圣诞节用Rust三周重写第二个版本，同时把row group限制去掉，改用两层数据演进（每个文件可以有不同chunks、不同行数）+ 文件级元数据统计系统对齐不同列的rows。效果是既能快速点查又能fast scan，还支持incremental backfill（加feature时不必重写原有列）和table branching的metadata isolation，适配多个researcher用agents做massively parallel数据实验的场景。
- **解读**：不是优化Parquet，而是换范式让“脏活累活本身就不存在”。

- **“剥离infra logic from research logic”的工作流革命**
- **原文引用**：「你的agent只要写一个小的Python UDF，剩下来的这种resilient distributed execution就我们来完成做就可以了」
- **案例还原**：舍长描述研究者让agent“把这个table驱虫一下”，agent能写出完美的Spark job但不会tune cluster，researcher得自己想数据多大、job长什么样、需要多少node/CPU/RAM，research velocity很慢。LanceDB把分布式执行封装掉，agent只写小UDF。他还提到perplexity score有100种算法、每种要调参试threshold，可以让agent一次生成10–100个版本做evaluation loop，这时多variant并发就依赖table format的metadata isolation。
- **解读**：AI agent提效的瓶颈往往不在智能，而在底层基础设施把复杂度推给了谁。

- **开源商业模式三代论与“三个月复制测试”**
- **原文引用**：「如果一个大厂，他把你的project开源的部分拿过去，他能不能用现有的资源，比如说三个月之内就能把你这个服务给复制了」「1.0……2.0是像比如Elastic或者Redis……3.0就是作为一个open source company，你的open source project和你的MONETIZATION的东西，其实是分开的」
- **案例还原**：舍长以Elasticsearch/OpenSearch fork为例说明2.0模式的脆弱性——大厂能自己做security compliance和scale up。3.0的例子是LangChain开源、付费在downstream的LangSmith和observability；LanceDB开源存储层、商业化在compute和data management层。他还引用Ali的观点说founder“能不开源就不要开源”，开源要连打两个本垒打（adoption和monetization），所需肌肉完全不同。
- **解读**：判断一个开源项目能否商业化，看大厂复制它的成本而非用户量。

- **多模态与world model的边界感**
- **原文引用**：「多模态并不是一个非常native的多模态，很多时候呢是大家把文件变成了text，然后在text上做各种东西」「world model是一个engineering plus research的problem」
- **案例还原**：舍长评价Midjourney图片漂亮但steerability不强，“不能指哪儿打哪儿”限制了design/marketing大众场景落地；视频生成方面模型没有physical understanding，杯子这一帧在这边下一帧飞到房间另一边——“因为它这个模型没有一个physics engine”。他指出李飞飞、杨乐坤、NVIDIA都有team在做world model，但“什么是world model，这个定义都没有一个共识”。
- **解读**：对做多模态产品的人，分清“看起来厉害”和“真正可控”是避免高估能力的清醒剂。

## 三大职业视角洞察

### ① 市场调研 & 用户研究
- **“客户一直在说”才是成功的discovery**：舍长自述的销售/访谈翻车案例极具方法论价值——他最初以为把技术牛逼讲清楚客户就会买，结果“客户完全没有兴趣”；后来把目标定为“introduction之后如果我一句话都不说，那my discovery就非常成功”，必须让客户一直说他的痛点和想解决的问题。这是用户研究里“少说多听”的极致版。
- **“technical inside nobody cares”**：你讲到了客户的痛点，但用你自己的技术语言描述，客户“没听过”——必须用客户的语言描述痛点才能connect。这直接对应用户研究中“翻译用户语言”的功夫。
- **需求侧信号很清晰**：企业用Microsoft SharePoint存了两个PB的数据不知道怎么办、自动驾驶需要搜索“雨天十字路口穿绿色雨衣的小孩被误认成树冠”这类长尾样本、研究者想用agents做100种版本的perplexity score实验——这些都是可以从对话中提炼的真实场景需求，说明调研要问“你的工作流卡在哪里”而不是“你需要什么功能”。
- **调研对象选择启示**：舍长的原话揭示“research lab最重要的是时间而不是monetary cost”，用户的决策逻辑与成本敏感度需分层判断。

### ② 品牌推广 & 营销
- **开源即distribution即standardization**：舍长明确说开源的两个advantage是distribution和standardization，这是2C/2B通用的内容与品牌策略——在early adopter群体建立高知名度，再向mainstream roll out。映射到营销：先在核心圈层成为默认选项。
- **“两个本垒打”揭示的营销与增长分阶段**：adoption的本垒打与monetization的本垒打所需expertise和muscle完全不同，且是super linear而非线性——提醒增长团队不要把品牌声量直接等同于变现能力。
- **抗复制门槛=营销护城河**：用“大厂三个月能否复制你的服务”作为3.0开源的分界线，这其实也是品牌差异化的检验——你的社区、标准、catalog集成（Lance Namespace接入各类actual catalog service）构成了复制成本。
- **企业集成即渠道**：与Spark、Ray、Gravitino等做深度integration和predicate push down，以及与enterprise catalog的无缝对接，是B2B“渠道即产品”的典型路径——每个集成点都是一次触达基础设施负责人的入口。
- **谨慎处理“AI公司用开源自己搭”的传播焦虑**：舍长用“时间是research最贵的成本”重新框定竞争，这是很好的叙事转换——把“他们会自建”转成“自建总成本更高”。

### ③ 电商运营
- **原生能力优于拼装**：舍长对vector DB“脱裤子放屁”的评价，本质是反对把一个环节copy出来放到另一个系统再map回来——电商运营中的“数据孤岛式拼装流程”（如先导出再处理再导入）同样是复杂度与转化损耗的来源。
- **增量更新与回溯的真实成本**：Iceberg/Delta加column后backfill必须重写整个table，Lance支持incremental backfill无需重写原列——对应运营中“改一个活动规则是否要全量重跑用户分层”这类成本问题，提示底层数据架构直接决定运营迭代速度。
- **多版本并发实验的contention问题**：多researcher、多ID、多variant并行实验时metadata isolation是刚需——对应电商A/B实验、多人群包并行的运营效率问题。
- **搜索即转化**：企业需要从海量PDF、slides、sales call（sales call即客服与销售记录）中提取intelligence、搭knowledge intelligence layer——这对应运营侧的知识库与客服检索场景，“直接在数据里search”而不是“copy到另一个系统”是体验与效率的分水岭。

### ④ 智能硬件 PM（AI时代新定义）
视频并未直接讨论硬件PM流程或ID设计/MD堆叠/电子设计demo，**以下为基于视频内容的解读与推论，非原视频事实**：
- **AI能真正发挥作用的阶段信号**：视频中AI agent已在“写数据处理代码”上被证明可行（agent能写出完美的Spark job），但**卡在资源规划层**（不会tune cluster，需要人想node/CPU/RAM）。映射到硬件PM：AI可生成规格文档、脚本、测试用例等“生成型产物”，但涉及资源约束决策（BOM成本、功耗预算、结构可行性）时仍不能替代PM。这是一个边界信号，但视频本身没有说硬件。
- **“剥离infra logic from research logic”是一种可迁移的职责切分思路**：视频的思路是把底层复杂度封装进平台、让用户只写小UDF——PM在AI时代可借用这种思路，把工具链复杂度封装掉，让团队聚焦决策本身；但这属于方法类比，不是视频结论。
- **物理世界的understanding短板（world model缺physics engine）**：舍长说video生成模型“不知道physical world”，杯子这一帧在这边下一帧飞到房间另一边。若借鉴到硬件/机器人方向的PM，这提示AI在物理约束验证上仍不可靠，必须具备物理世界的校验环节——但这仍是推论。
- **边界结论**：逐字稿中**没有出现**ID图、MD堆叠、电子设计前期demo、AI辅助CAD等具体内容，无法确认任何相关工具或流程信号。视频中唯一与“AI+工程”相关的具体事实是agent写代码强、做资源规划弱，以及research领域用agents做massively parallel实验。智能硬件PM的专业结论需另行获取信息，不应从本视频推断。

## 精彩原句摘录

1. **「作为一个open source公司，那得连续打两个home run，一个是open source adoption的home run，然后第二个才是go-to-market monetization的home run。这两个home run所需要的expertise和muscle是完全不一样的」**（中段）——开源创业最重要的心理预期管理：别把社区热度自动算成钱，两场是不同的比赛。
2. **「对research来说，最重要的其实是时间，而不是monetary cost」**（中段）——B2B定价与叙事的核心：卖给研究型客户的是时间节省和velocity提升，不是便宜。
3. **「技术inside nobody cares。You have to understand what their pain points are……你得知道用什么样的语言去描述他们这个痛点，你才能真正的跟他们connect」**（结尾）——所有对客户沟通的人（销售、PM、研究者）都该刻在桌上的话：技术自嗨无效，痛点必须用对方的语言讲。
4. **「创业成功的过程就是你修复的速度比发错速度稍微快一点点就够了」**（结尾）——对抗完美主义的创业算式：不必零错误，修复>发错即可。
5. **「明明它是text，然后你再搞一堆vector，然后最后还要再map到text里面，很奇怪」**（中段）——工程师审美也是产品判断力：动辄加一层系统往往是在制造复杂度而非解决本质问题。

## 适合人群

最适合三类人：一是正在考虑AI创业方向（尤其数据基础设施、开发工具）的创始人和准备入局的人，视频给出了清晰的赛道逻辑、商业模式三代论和可迁移的判断标准；二是AI研究员/数据工程师，视频对Parquet、vector DB、table format、data curation的技术拆解非常具体；三是B2B销售、产品经理和用户研究者——“技术inside nobody cares”和“成功的discovery是自己一句话不说”这两段对任何做客户访谈的人都值回票价。