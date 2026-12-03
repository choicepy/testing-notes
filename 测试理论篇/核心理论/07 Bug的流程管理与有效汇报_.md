# 什么是Bug？
首先，bug是没有统一的概念的。<font style="background-color:rgba(252,249,150,1);">再次强调，不同的人在不同的项目中，对同一个事物可以有不同的叫法，对同一个叫法可能有不同的理解，这必须具体情况具体分析</font>。

可能的bug定义有很多，在特定的语境下，特定的项目中，这些定义都对。当有人跟你讨论bug的时候，你需要询问并理解他们对bug的定义，然后在他们的语境下进行沟通。

一些可能的bug定义包括但不限于：

+ <font style="background-color:rgba(252,249,150,1);">与需求文档有矛盾，或者不符合需求文档的功能</font>

有可能功能错了，有可能需求错了，有可能都错了。

+ <font style="background-color:rgba(252,249,150,1);">与其他文档矛盾等等，比如与用户手册不符</font>
+ <font style="background-color:rgba(252,249,150,1);">与设计目标不符的功能</font>
+ <font style="background-color:rgba(252,249,150,1);">与公司标准或规定不符的功能，比如公司规定用户数据不能由外网访问</font>
+ <font style="background-color:rgba(252,249,150,1);">与行业标准不符的功能</font>
+ <font style="background-color:rgba(252,249,150,1);">会让公司形象受损，比如拼错了公司的名字或公司的logo</font>
+ <font style="background-color:rgba(252,249,150,1);">与软件的其他模块交互很困难的功能</font>
+ <font style="background-color:rgba(252,249,150,1);">使软件产生了错误的运行结果的功能</font>
+ <font style="background-color:rgba(252,249,150,1);">使软件产生了容易引起误解的运行结果的功能，比如，显示用户注册成功了，但其实没成功</font>
+ <font style="background-color:rgba(252,249,150,1);">特别浪费用户时间的功能</font>
+ <font style="background-color:rgba(252,249,150,1);">任何错误或者说会导致系统报错的功能</font>
+ <font style="background-color:rgba(252,249,150,1);">会导致系统出错的底层错误</font>
+ <font style="background-color:rgba(252,249,150,1);">任何被发现之后需要修改的功能</font>
+ <font style="background-color:rgba(252,249,150,1);">让用户无法得到他合情合理的预期结果的功能</font>

什么叫合情合理，有的用户会有一些不合情理的预期，比如希望抽奖一定能让自己被抽到。。。

+ <font style="background-color:rgba(252,249,150,1);">让其他角色，比如技术支持人员无法得到他合情合理的预期结果的功能</font>
+ <font style="background-color:rgba(252,249,150,1);">会让某人感到头疼的功能</font>

还记得我们的那个小例子程序吧：

```json
Input A	//程序接受用户输入的整数并分别保存在A和B两个变量里
Input B
Print A/B
```

然后这个程序就会报错说除数不能为零，那这个是不是bug？

有的团队称之为bug，有的叫它error，有的叫它fault，有的叫它failure，还有叫issue，叫defect的，我在诺基亚时这种都叫pronto，好，不说英文，说中文，有的团队发现的bug叫“问题”，报bug叫提“问题单”，有的地方就叫它 bug，总之叫什么都有可能。其实，叫什么都不重要，我们都知道这个“问题”就算不叫bug，它也是广义上的bug，所以遵循项目组的习惯叫法即可。

<font style="background-color:rgba(252,249,150,1);">在本教程中，bug的定义，我们把任何会导致软件产生不必要的质量问题的东西称为bug</font>。

注意，<font style="background-color:rgba(198,240,189,1);">不是所有的质量问题都是bug</font>。

比如，开车如果撞到墙，车会被撞破，这是不是bug？这并不是车的bug，而是开车撞墙的驾驶员的错。。。驾驶员不应该开着车去撞墙，那么这个是不是质量问题，可不可以修复呢？可以。你开装甲车就不怕撞墙了，撞上去车没事，墙破了。那为什么不修？因为装甲车太贵了，而且买不到。这个例子和我们的软件功能正好可以类比，软件上有很多功能不是无法实现，而是实现成本太高了，这是bug吗？不，<font style="background-color:rgba(252,249,150,1);">这是质量上的限制或者缺陷，但是是基于成本的考量而设计成这样的“功能”</font>。



当我们考虑一个问题是不是bug的前提是，我们需要理解质量：

质量是多维度的。

+ <font style="background-color:rgba(252,249,150,1);">(Reliability)可靠性，这程序可以不出错地运行多久？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Usability)可用性，用户用起来方便吗？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Maintainability)可维护性，维护方便吗？支持蓝绿部署吗？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Testability)可测试性，好测吗，页面会不会太动态导致无法自动化？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Functionality/capability)功能性，这软件能做啥？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Speed)速度，这程序操作起来卡吗？慢吗？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Scalability)可伸缩性，当用户数量暴增时，服务端可以方便地扩容吗？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Localizability)本地化，要推出国际版本时，支持多少语言？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Documentability)文档完善程度，有帮助文档吗，有用户手册吗？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Trainability)培训成本，用起来难吗，要培训多久能学会？</font>
+ <font style="background-color:rgba(252,249,150,1);">(Technical-supportability)可技术支持性，比如是否具备完备的日志系统、错误分析流程等。</font>

维度有很多，这就需要测试人员对问题建立系统性的思维，我们更需要的是具体问题具体分析，对每个问题是不是bug，都要结合项目实际情况来考虑，而并没有放之四海而皆准的准则来判断一个问题是不是bug，需不需要修。

在考虑问题要不要修的时候，虽然我们主要听领导的，但<font style="background-color:rgba(252,249,150,1);">测试人员还是要考虑各个角色的看法</font>。

比如：

+ 开发
+ 运维
+ 客服
+ 风控
+ 产品
+ 领导
+ 技术支持
+ 用户
+ 等等

一个问题需不需要修，不同角色的看法可能不同，但如果一个bug你预先知道即使提出来，所有角色的人都不在意，那我建议你也别提了。<font style="background-color:rgba(252,249,150,1);">反过来说，只要你觉得这些众多角色中哪怕有一个人对这个问题可能认为需要修复，那就要报出来</font>。但我们要注意，这个问题并没有结束，bug不是报出来就完事了。为了提高产品质量，我们希望bug尽量被修复掉，我们先来看看bug报上去之后的流程，具体怎么报bug下面再说。

# Bug的汇报和处理流程
## 最基本的流程
不同的公司，不同的项目组，对bug的处理往往遵循不同的流程，但是其中的一些最基本的流程基本上可以说每个公司都是一样的，比如下面这个流程。

![最基本的流程](images/07/01-最基本的流程.png)

## 加入了bug确认的流程
<font style="background-color:rgba(252,249,150,1);">在一些项目组中，还会有人对bug进行确认，有时甚至有专人负责分配bug给对应的开发</font>。当我在诺基亚工作时，项目组有一个test coordinator的角色，作为测试协调员，负责对一些复杂的系统集成问题进行分析，并与许多scrum研发小组协同工作，寻找问题的根本原因root cause，并根据其根本原因把问题分配给对应的研发小组。而我也曾经在一些项目外包的项目中做测试，此时我并不知道开发是谁，我们在这种项目中做测试时，往往把发现的bug报给与客户方沟通的中间人，由他来分配bug。另外，当我在一些scrum研发小组内和开发一起工作时，我发现的bug我很清楚应该报给谁，<font style="background-color:rgba(252,249,150,1);">这种情况，我可以直接找当事人来确认这个bug，并把bug分配给他</font>。

当然，在另外一些项目中，开发直接来确认这些bug。

那么怎么确认？

<font style="background-color:rgba(252,249,150,1);">开发人员需要打开这个bug的报告单</font>，通常在某个bug管理系统里，比如jira，禅道，bugfree，bugzilla等等。<font style="background-color:rgba(252,249,150,1);">然后阅读测试人员报bug时提供的信息，尝试重现这个bug</font>。

这里特别要注意两点：

<font style="background-color:rgba(252,249,150,1);">第一点，如果测试人员写的bug描述含糊不清，开发人员很可能看不懂</font>。由于不同地区的中小学语文教学水平参差不齐，以及不同的人在不同的环境下不同的生活习惯，对同一个事物的描述和对同一句话的理解也很可能不同。当开发人员打开一个看不懂的bug时，他们是无法处理的。此时，只能把bug打回给测试，这将浪费很多时间。<font style="background-color:rgba(252,249,150,1);">即使你发现的这个bug很严重，但是由于报告写得不清楚，很可能别人看不出来它很严重</font>。

<font style="background-color:rgba(252,249,150,1);">第二点，如果测试人员的bug描述里没有说明为什么这个问题严重，那么很可能这个问题会被当作不严重的问题来处理</font>。而我们有些测试人员特别热衷于测试一些边界值等边边角角的case，然后让开发去修。这里，我不能说所有边界值都不重要，但我们真的需要明确测试时的优先级，<font style="background-color:rgba(252,249,150,1);">最高的优先级在于走通主要流程和发现主要的bug</font>，而不是去寻找边边角角的小错误，当你整天报告一些无关紧要的小错误时，你就渐渐在开发心中被贴上了标签：“这个人报的bug都不太重要”。所以，<font style="background-color:rgba(252,249,150,1);">当我们报bug时，一定要写清楚这个bug为什么重要，为什么严重，为什么需要修</font>。边界值如果会导致安全问题，那么它可以是很重要的bug，但有的时候边界值仅仅是一个用户根本不会去输入的值，这需要具体情况具体分析。

![加入确认的流程](images/07/02-加入确认的流程.png)

## 更加完整的流程
在一个bug得到确认之后，需要进行后续处理，后续处理一般是下图这样的流程。注意，在不同的项目中，开发和测试对bug的态度也往往不同，这往往取决于项目类型、公司类型、绩效考核标准、上级给的压力、心情、习惯、项目截止时间、测试人员地位等等。

![更加完整的流程](images/07/03-更加完整的流程.png)

值得注意的是，<font style="background-color:rgba(252,249,150,1);">对bug的处理是一个过程，往往需要测试人员与开发人员共同参与，测试人员在开发人员研究怎么处理这个bug时不能缺席</font>。我们需要知道，开发人员对bug的处理意见并不一定是最佳方案，有时候，由于屁股决定脑袋，开发人员也会选择一些与项目大方向违背的处理方案。此时，如果测试缺席，则项目风险将会加大。

举例来说，当项目是由乙方外包人员做，而测试是甲方公司自己做，那么bug往往会得到修复。而角色刚好反过来的项目则更可能得到开发人员“这不是一个bug”的反馈，这是由于外包人员习惯性遵循“不与客户争论”、“按客户说的做”的思路来办事，外包人员内心深处很容易产生一种“你们想怎么搞我就给你们怎么做，项目成功失败都与我无关”的想法。

再举个例子，当项目工期紧且上级给的压力大的时候发现了一个不是十分严重的bug。开发人员倾向于“加班修好这个bug”，而测试人员可能倾向于“建议以后再改”。为什么呢？因为以后再改会给开发带来一个未来的负担，开发更倾向于哪怕加班也把事情做掉。但是，开发人员并不能准确估计工作量以及这个bug会带来的其他风险。所以，他们可能为了修复这个bug，加班到晚上9点，然后把东西丢给测试，自己下班去了。测试人员则有与开发不同的视角，测试人员想的更多的是“我不能漏bug”，所以如果bug不严重，测试就不希望开发再做修改。因为谁知道开发改这个bug时会不会引入新bug呢，剩下的时间还够不够把所有的东西再测一遍？往往是不够的，即使够，测试也不想在晚上9点开始加班测试测到半夜。

测试和开发，对于修不修一个bug的观点都在一定程度上受到自己角色的影响，<font style="background-color:rgba(252,249,150,1);">但现在的项目中，起主导作用的往往既不是开发也不是测试，而是领导，所以这种争论往往需要领导拍板</font>。当一个项目组有一个不懂“测试是需要花时间的”，“改bug可能引入新bug”的领导的时候，测试工作会格外困难。遇到这种情况，测试有必要经常向领导汇报并有意无意地给领导科普。

当一个bug被提交到经理之类的领导那边的时候，他可能做出以下决定：

+ 把bug分配给另一个开发去修
+ 给bug定一个优先级
+ 决定不修这个bug
+ 把bug打回并说“这是一个功能，不是一个bug”
+ 也可能要求更多关于这个bug的信息，比如bug的重现频率，bug影响哪些模块，如果修需要多长时间等等

<font style="background-color:rgba(252,249,150,1);">测试人员特别要注意其中的优先级</font>。有很多测试人员往往会自行决定这个bug优先级高，那个bug优先级低。但这种判断的依据在哪里？<font style="background-color:rgba(252,249,150,1);">优先级应该由项目管理人员来决定</font>。测试人员可以说“这个bug很严重”，但<font style="background-color:rgba(252,249,150,1);">到底要不要优先修复，这需要从整个项目的角度，由领导决定，而非简单地根据bug严重不严重来决定要不要先修</font>。

从技术角度来看，<font style="background-color:rgba(198,240,189,1);">一个bug的修复优先级，往往也与它严重不严重没有必然关系</font>。我们来看一个例子：当我们在一个功能模块上发现了一个重大bug和几个轻微bug时，有可能把这几个bug一起修复掉会比较好。而先修复重大bug，然后在后面的迭代中来慢慢修复这几个轻微bug，并不是一种很好的做法，因为这意味着开发需要一遍又一遍地修改这个模块，每一次修改，测试人员都要去验证有没有引入新bug。因此，轻微的bug也可能得到较高的优先级来优先修复。

再给大家举一个严重bug也不修复的例子，<font style="background-color:rgba(198,240,189,1);">并不是说bug严重就一定会优先修的</font>。当我们遇到一个严重bug，修复这个严重bug需要巨大的成本，比如可能导致其他更多的重要功能受到影响时，有时，我们宁可砍掉这个功能，等下一个版本再发布这个功能。此时，严重的bug仍然得到了一个较低的优先级。大家如果玩手游，可能会发现很多著名手机游戏，在某一个版本的新功能引入重大bug时，做的事情并不是紧急修复，而是把这个功能先砍掉，再慢慢修，有时甚至能因为一个bug，把这个新功能拖很多个版本。

## 当bug得到修复之后的流程
![修复后的流程](images/07/04-修复后的流程.png)

开发修复bug之后，测试人员需要对bug进行验证。

此时的验证应该包括：

+ <font style="background-color:rgba(252,249,150,1);">这个bug修好没修好？</font>
    - 有时开发理解错了，根本没修，还把另外的功能改错了。。。
    - 有时开发在一些模块上修复了这个bug，但是另外一些模块上没修复。
+ <font style="background-color:rgba(252,249,150,1);">修这个bug有没有导致一些其他副作用，或者引入新bug？</font>
    - 有时为了修一个bug，开发想了一个很神奇的机制，而这个神奇的机制本身会导致另外一些功能受到影响。注意，开发的大多数神奇的机制、奇妙的想法都很值得测试人员深入挖掘它的副作用。有时在修复一个bug时，开发无意识地引入了新的bug。
+ <font style="background-color:rgba(252,249,150,1);">这个bug的根本原因得到解决了吗，还是开发仅仅做了一个workaround来绕过了问题。</font>
    - PS：workaround指不从根本原因上修复bug，而是想了一个其他办法绕过bug。比如，服务器磁盘空间不足的bug，从根本原因上解决，需要找到大量占用磁盘空间的原因是什么，并评估这样的占用是否正常，对不正常的地方进行修复，然后建立一套科学的磁盘空间清理机制，甚至外挂一些额外的磁盘。而绕过这个bug则只需要登录上服务器，删除一些大文件，让此时的磁盘空间占用率下降一点，表面上看修好了，实际上再过一两天又复发。

## 最后的流程
在验证bug被修复后，根据项目组的要求，测试人员可能需要关闭bug。并在以后用bug管理系统来出一些报表，比如“release 1.0的bug列表”、“最近3个release的bug数量变化”等。有些项目组会要求测试人员在关闭bug时注明在什么环境什么版本上验证过bug，并附上相关报告或日志。这也取决于项目组的要求。事实上整个bug的报告和处理流程都是取决于项目组的要求，如果你是项目组唯一的测试人员，并且需要你来构建bug的处理流程，那么你可以参考上面提过的流程，<font style="background-color:rgba(252,249,150,1);">选择一个你的项目组成员容易接受的、不太复杂的流程</font>，来作为你们的bug处理流程。

# Bug汇报的原则
当测试人员需要填报一个bug时，我们称之为“<font style="background-color:rgba(252,249,150,1);">提bug</font>”或者“提<font style="background-color:rgba(252,249,150,1);">问题单</font>”。在提bug时，我们需要遵循一些原则：

1. Bug的描述要尽量<font style="background-color:rgba(252,249,150,1);">精确</font>，避免歧义。
2. Bug的描述要尽量<font style="background-color:rgba(252,249,150,1);">完整</font>，提供足够的信息，不要让别人猜你是什么意思，包括附带各种相关的<font style="background-color:rgba(252,249,150,1);">日志、环境信息</font>、发现问题后的<font style="background-color:rgba(252,249,150,1);">原因初步分析</font>、可能产生的<font style="background-color:rgba(252,249,150,1);">风险</font>等。<font style="background-color:rgba(252,249,150,1);">不可随意提交一张截图当作bug描述</font>，当时看似没问题，但这会导致以后这个bug单的意义被遗忘，当需要做一些统计时谁也不记得这个bug是什么问题。
3. Bug的整个生命周期都需要测试人员进行<font style="background-color:rgba(252,249,150,1);">跟踪</font>，关注及<font style="background-color:rgba(252,249,150,1);">推动对bug的处理</font>，测试人员还需要对不合理的处理方案提出<font style="background-color:rgba(252,249,150,1);">异议</font>，而非提上去就完事了。
4. Bug的描述中应<font style="background-color:rgba(252,249,150,1);">避免直接对Bug的修复方案提出意见</font>，除非这些意见经过团队讨论或已经得到相关技术专家认可。我们提出问题，但不直接解决问题。问题的解决是需要多方面考量的，应当交给团队或技术专家负责。
5. Bug的提交一般提交在<font style="background-color:rgba(252,249,150,1);">Bug管理系统</font>中，比如Jira，禅道，mantis，Bugzilla等。如果当前公司没有任何Bug管理系统，应该考虑开始使用这些工具，而不应该使用邮件、文档等易被忽略，易丢失的载体来提交Bug。但对于与Bug相关的技术讨论可以通过邮件等形式，只不过最后这些讨论需要附加到Bug管理系统中去存档。
6. 当Bug被提交后，测试人员应当判断<font style="background-color:rgba(252,249,150,1);">是否需要针对这个Bug新增测试用例</font>，用于回归测试，避免同样的问题再次出现。
7. 当Bug被提交后，测试人员应当与开发人员等相关角色<font style="background-color:rgba(252,249,150,1);">共同分析这个Bug产生的根本原因</font>。比如是需求缺陷，设计缺陷，编码缺陷，还是环境问题，脚本问题，亦或原因不明。根据不同的根本原因，可能以后可以采取不同的预防措施，减少同类问题的出现。特别地，<font style="background-color:rgba(198,240,189,1);">对生产环境上被用户发现的严重Bug，整个开发团队应该共同做这个分析，而不是把锅扣在谁的头上就完事了</font>。扣锅是<font style="background-color:rgba(198,240,189,1);">“懒政”</font>，锅扣了，问题并没有解决，下次还会发生一样的问题。基层管理人员由于自身管理素质缺乏，往往通过“扣锅”来逃避自己在项目管理上的各种过失与不力。我们应当理性地认识到，在软件项目过程中，任何角色都有可能犯错，并不会因为“测试”、“开发”、“经理”这样的头衔差异而使得“某人不应该犯一丁点错误”，“某人犯错可以被原谅”，“某人犯了错误也是下属的锅”这样不合理的判断成立。
8. 当某个Bug是偶现的，开发无法复现时，这个Bug可以被<font style="background-color:rgba(252,249,150,1);">推迟或暂时关闭</font>。往往很多偶现的Bug都是有背后的原因的。测试人员<font style="background-color:rgba(252,249,150,1);">应当汇报偶现的Bug</font>，而不是因为这个问题出现几率低，就不报了。开发人员应当尝试收集相关日志，判断出问题的点，而不是因为这个问题出现几率低，就不修了。

# Bug汇报的格式
首先给出一个一般的Bug汇报格式。

<font style="background-color:#F9EFCD;">标题：xxxxxx（较为简略的概述）</font>

<font style="background-color:#F9EFCD;">详细描述：xxxxxx（较为详细的概述）</font>

<font style="background-color:#F9EFCD;">严重程度：高，中，低（Bug是否严重，严重的Bug一般要先修。但不严重的Bug也可能要先修，比如这个Bug和某个重要功能相关，现在不改可能导致以后无法改或很难改。又比如公司logo拼错了之类的问题，虽然不严重，但问题影响不小）</font>

<font style="background-color:#F9EFCD;">优先程度：高，中，低（Bug是否要先修，这一点测试人员是无法单独决定的，需要研发团队给出意见）</font>

<font style="background-color:#F9EFCD;">分配人：某开发或某经理（把Bug提交给谁，这至关重要）</font>

<font style="background-color:#F9EFCD;">步骤：（问题重现的步骤或发现的步骤）</font>

1. <font style="background-color:#F9EFCD;">xxxxxx</font>
2. <font style="background-color:#F9EFCD;">xxxxxx</font>
3. <font style="background-color:#F9EFCD;">xxxxxx</font>

<font style="background-color:#F9EFCD;">预期结果：xxxxxx（假如系统没bug，此时应该看到什么样的结果）</font>

<font style="background-color:#F9EFCD;">实际结果：xxxxxx（现在实际看到了什么样的结果）</font>

其中如果每个步骤都有自己的预期结果和实际结果，那么也可以这样写：

<font style="background-color:#F9EFCD;">步骤：</font>

1. <font style="background-color:#F9EFCD;">xxxxxx，预期结果：xxxxxx 实际结果：xxxxxx</font>
2. <font style="background-color:#F9EFCD;">xxxxxx，预期结果：xxxxxx 实际结果：xxxxxx</font>
3. <font style="background-color:#F9EFCD;">xxxxxx，预期结果：xxxxxx 实际结果：xxxxxx</font>



根据具体项目不同，我们需要在这个一般的Bug汇报格式上做增减，比如可以增加：

<font style="background-color:#F9EFCD;">环境：发现问题的环境是哪一套</font>

<font style="background-color:#F9EFCD;">标签：用于把问题归类，比如release_20200830 发现的bug</font>

<font style="background-color:#F9EFCD;">发现版本：发现问题的版本</font>

<font style="background-color:#F9EFCD;">修复版本：修复问题的版本（关Bug的时候填）</font>

<font style="background-color:#F9EFCD;">模块：问题属于哪个模块</font>

<font style="background-color:#F9EFCD;">重现频率：问题复现的频率，可以填：“高”、“中”、“低”、“只发现一次”，也可以填“平均5次里出现2次”这样的描述</font>

这类增加的字段，大多用于出统计结果。可以通过分析多个迭代的数据，发现团队开发过程中的问题，比如Bug集中于哪个模块等等，后期可以做很多可视化的分析。

# Bug汇报的案例
问题单案例1：

<font style="background-color:#F9EFCD;">标题：用户注册时填写错误的邮箱地址格式时，应该在填写时直接出现错误提示</font>

<font style="background-color:#F9EFCD;">详细描述：当新用户进入用户注册页面后，在填写邮箱地址时，如果填写了错误的邮箱地址格式，应该在填写时直接在页面上出现红色错误提示，但现在没有任何提示，而是在用户点了注册按钮后，出现Unknown Error的错误信息。</font>

<font style="background-color:#F9EFCD;">严重程度：高</font>

<font style="background-color:#F9EFCD;">优先程度：高</font>

<font style="background-color:#F9EFCD;">分配人：某开发</font>

<font style="background-color:#F9EFCD;">步骤：</font>

1. <font style="background-color:#F9EFCD;">打开网站首页https://xxx.xxx.xxx</font>
2. <font style="background-color:#F9EFCD;">点击右上角“注册”进入用户注册页面</font>
3. <font style="background-color:#F9EFCD;">填写以下信息：</font>
    1. <font style="background-color:#F9EFCD;">用户名：张三</font>
    2. <font style="background-color:#F9EFCD;">密码：666666</font>
    3. <font style="background-color:#F9EFCD;">邮箱地址：123456789@@@gmail.com</font>
4. <font style="background-color:#F9EFCD;">点击注册按钮</font>

<font style="background-color:#F9EFCD;">预期结果：步骤3中用户填写完邮箱地址后应看到红色错误提示：请输入正确的电子邮件地址</font>

<font style="background-color:#F9EFCD;">实际结果：步骤3时没有任何错误提示，步骤4提交表单之后出现了Unknown Error</font>

<font style="background-color:#F9EFCD;">环境：测试环境1</font>

<font style="background-color:#F9EFCD;">截图：（假装这里有2张图，而且图1还圈出来了应该有错误提示的地方，图2则直接显示了Unknown Error）</font>



问题单案例2：

<font style="background-color:#F9EFCD;">标题：【偶现】当已登录的用户反复刷新购物车详情页面，有时会导致购物车内容无法显示。</font>

<font style="background-color:#F9EFCD;">详细描述：当用户进入购物车详情页面并反复进行刷新，有时会导致购物车内容无法显示，出现频率大约刷新10次会有1次，页面直接卡住，出现错误信息：Whitelabel Error Page</font>

<font style="background-color:#F9EFCD;">严重程度：高</font>

<font style="background-color:#F9EFCD;">优先程度：中</font>

<font style="background-color:#F9EFCD;">分配人：某开发</font>

<font style="background-color:#F9EFCD;">步骤：</font>

1. <font style="background-color:#F9EFCD;">使用用户“张三”打开网站首页https://xxx.xxx.xxx</font>
2. <font style="background-color:#F9EFCD;">从上方导航进入购物车页面</font>
3. <font style="background-color:#F9EFCD;">反复刷新页面</font>

<font style="background-color:#F9EFCD;">预期结果：页面被正常刷新</font>

<font style="background-color:#F9EFCD;">实际结果：当刷新次数较多时，会出现如下截图所示错误</font>

![案例2错误截图](images/07/05-案例2错误截图.png)

<font style="background-color:#F9EFCD;">环境：测试环境2</font>

<font style="background-color:#F9EFCD;">重现频率：平均10次刷新出现1次</font>



最后强调一点：<font style="background-color:rgba(252,249,150,1);">在提问时，也请遵循提Bug的原则和格式，不要让别人猜你遇到了什么问题。</font>

