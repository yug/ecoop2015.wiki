这个wiki是我参加curry on和ecoop2015的参会小结

# Curry On
  Curry On是一个新的、年度非盈利会议，主要讨论工业界编程语言所面临的挑战，他的组织者是来自美国东北大学(Northeasten University)的Jan Vitek，一个编程语言届活跃的组织者。会议主要邀请了有几年或者更长时间的持续项目owner，这些项目对工业界有价值，而且还在持续更新中。

### 会议的人和事

和一般的学术会议不同，Curry On的主讲人全部都是工业界和学术界的资深架构师和教授，会议基本代表了当前编程语言领域最高的影响力和代表水平。知名学者有：Bjarne Stroustrp(C++), Brendan Eich(Javascript)，Cliff Click(JVM)，Philip Wadler(Haskell),Andy Gordon(Probablistic), Felix Klocks(Rust), Jeff Bezanson & Stefan Karpinski (Julia), Roland Kuhn(Akka), Ben Tizer(V8)，Julia Lawall(Coccinelle)等。

会议的主题，包括主流语言、语言设计、领域特定语言、虚拟机技术、概率编程模型、literate编程、分布并行编程模型、程序检测工具等。会议的主题，我们做进一步细分，大概可以分成：

## 主流语言进展
1. C++
2. Javascript  

主流语言进展一共有2个主流语言的作者做报告，C++的Bjarne Stroustrup和js的Brendan Eich，表达的主要观点是语言的生态是逐步形成的，社区主流语言需要长时间、大规模的投入，静态语言贴近硬件的性能和动态语言的灵活性保证了这两个语言的成功，下一步C++将会继续朝表达抽象概念和安全性方向演进，js已经成为web标准的情况下，将朝着web assembly和框架延伸的方向继续发展。

##  语言设计
3. Kotlin: Challenges in language design
4. Crystal: a programming language for humans and computers
5. Julia: Numerical Applications Pushing the Limits of Language Design
6. Pyro – Typing Python in Python
7. Some of the Things That Macros Do
8. Tern: Practical Type Inference for JavaScript Editing
9. GS Collections: Echoes of Smalltalk’s Past
10. Pony: making it easy to write efficient, concurrent, data-race free programs
11. Rust: A Type System You Didn't Know You Wanted  

语言设计蕴含了9个演讲者，内容包括语言类型系统设计、数值计算语言的设计、无类型语言的类型推导、宏设计、语言的安全模型等5大主题，主要观点是类型系统设计必须包含前向兼容、在新的类型上才能发挥新的优化作用、老系统上必须做出妥协，无类型语言的类型推导实际有不少作用，可以提前发现动态语言的一些问题，但是还在不断开发中。为了发挥全性能，llvm是个非常好的后端，优化能力极强，且包含jit，应尽可能的接入llvm后端，并提供实时git代码的llvm输出。语言的安全需要提供特别的关键字和内存模型，比较好的内存无竞态模型是，写访问独占，读访问共享。

## 编程范型(literate programming)
12. Strongtalk(literate programming)
13. Pull > Push: Please stop polluting our imperative languages with pure concepts

编程范型包含2个作者，主要观点是编程语言应该为编程者服务，不应该引入过多地复杂概念为定义语言本身服务，语言的一个流派可以是传承文档为中心目标，尽可能通过嵌入程序来说明文档的内容，整个编程是说明式、演示型的，可嵌入、结果快速显示、无环境负担可以是编程语言提供的核心特色，这就是literate programming。另外一个，现代语言中越来越多地引入函数式特性，这些特性加入后是的原有比较简单地模型变得复杂，这些复杂的概念比如Monad又会让开发者难以掌握，我们可以尝试减少一些这些概念的引入，就使用原有的语言来表达，看起来效果差不多。

## 虚拟机优化(Virtual Machines)
14. Speed at a Price: The Evolution of V8 and the Challenges of Research in a Billion User VM
15. Bits of Advice for VM Writers
16. LLVM for JavaScript

虚拟机优化是当前热门领域，3篇报告都来自工业界(google, Sun, apple)，说明工业界在现实产品压力下，在动态语言的优化上远远走在学术圈的前面。虚拟机优化方面，有以下特点：建立有目标的回顾测试应用和benchmark，快速迭代情况下框架设计更新比较难，现实情况下有时候也需要反优化，动态运行时搜集的profile对优化指导作用非常大，未知应用在部署前预测对应的性能是工业界的普遍难题。在动态优化技术上，类型语言jvm和动态语言js的优化方式和手段还有些不同，hotspot JVM的优化由于做的时间最久，技术上走在其他语言前面，很多hotspot技术有可能后面移植到动态语言虚拟机上。

## 语言并发和分布式编程模型
17. Akka Typed: Between Session Types and the Actor Model
18. Encapsulating replication, high concurrency and consistency with CRDTs
19. Structured Synchronous Programming

语言的并发和分布模型现在比较热，Akka和actor模型被业界广泛应用，在actor强类型模型上扩展类型系统，实现特定的安全性质也是当前研究和应用热点。在分布式应用更新上，有了一些新的理论和模型支持，有可能实现动态、同步更新，这些创新来自inria，是学术界的代表。

## 程序查错机制与测试框架
20. Coccinelle for the Working Programmer
21. QuickCheck: from invention to product

这个领域介绍了2个业界热点，Coccinelle是做了大概有10年的模式查错工具，它的特点是可以扩展的模式语言，并支持数据流敏感的模式匹配。在linux内核领域帮助检查了很多的隐式错误，这些错误用其他工具很难察觉，非常有效。这里给一个实例：
```
static int wp384_final(struct shash_desc *desc, u8 *out)
{
   u8 D[64];

   wp512_final(desc, D);
   memcpy(out, D, WP384_DIGEST_SIZE);
   memset(D, 0, WP512_DIGEST_SIZE);

   return 0;
}
```
它的描述语言是
```
@@
identifier x;
expression ct;
type T;
@@

T x[......];
... when any
... when exists
- memset(x,0,ct);
+ memzero_explicit(x, ct);
... when != x
    when strict
```
Quickcheck 则是根据给出的规格，自动产生测试案例的技术，在各种函数式语言中广泛应用，现在也用在c的自动测试样例生成上。


## 领域编程语言抽象
22. Servant: a type-level DSL for web APIs
23. Making Embedded Domain Specific Languages a Practical Reality
24. How to be a good host: miniKanren as a case study
25. Data Manipulation using Programming By Examples and Natural Language
26. Everything old is new again: Quoted domain specific languages
28. Post-FRP Frontend Programming
29. Let's be mainstream! User-focused design in Elm

领域编程方向很热，本次一共7个报告。强类型嵌入dsl有2个题目，其中1个展示web api的dsl，类型系统可以帮助生成web、文档、代码和逻辑。另1个讨论了dsl语言的诊断和报错和宿主语言分离，提供友好用户界面的问题，利用类型系统约束提供更友好的出错分析，甚至可以将这个工作推回宿主语言haskell。Phil Wadler提出了一种新类型的DSL, 可称为Quoted DSL，qdsl利用宿主语言的宏(macro)系统生成宿主语言的代码，实现灵活和定制的目的，在宏语言(racket)上有较广泛的前景。还有2个题目是前端（界面）编程，这个主要是用FRP(Functional Reactive Programming）原理，把所有的外部输入都抽象成事件序列，通过定义在序列上的回调，来实现特定逻辑，是建立在函数式框架上的新型方案，我们指导前端编程非常繁琐，需求量很大，使用类型系统和框架，我们可以组织一些事件和模型，简化前端编程

## 概率编程模型
30. Empowering Spreadsheet Users with Probabilistic Programs
31. It Probably Works

这个方向和我们关系不太大，由于时间的关系，我们没有听相关的报告。

我们选取了几个重点报告题目做分析：

## C++进展报告(What if anything have we learned from C++?)

C++ 作者Bjarne Stroustrup的报告.
### 目的

* C++语言，没有道歉、没有攻击，没有语言比较

### C++历史

* 1980那个年代，内存<1MB，频率<1MHZ, "每个人"都"知道""面向对象"太慢、有点特殊、对一般人太难(我的程序到底调用哪个函数，我不知道?)
* C++ == Simula(面向领域抽象) + C(汇编＋c) + 一般编程抽象
* C++意味着1.直接操作硬件，2.零开销抽象，很多想法来自操作系统OS，C++后续演进遵循上面的2个原则，更好地支持现代硬件

和技术。
* +就是＋,x就是x，连续的对象组成数组和结构，所有的对象映射到“原始内存"
* 早期设计原则：c兼容性，C++之下没有语言(除了汇编)，Simula类和类层次结构, 范型编程和操作（宏），构造器和析构器，

通过库来支持并发（Stroustrup博士本身就是并发博士，熟悉14种并发模式，最后决定用库）
* 80-90年代，人们对C++的印象：C++是面向对象语言，常规、简单、流行、错误的，人们批评C++设计糟糕(与c兼容)，类层次设计、虚函数、Free-standing 函数、范型编程时不必要的麻烦。实际上,C++是通用程序语言，偏向系统底层编程，支持范型编程、面向对象等

### 语言的谎言

* 语言的谎言1:简单语言，老师希望简单语言去教学，研究人员希望简单语言去操作，程序员希望简单语言去编程，开发者希望强大语言去使用，“每个人”都想“简单语言”，只需要再增加2个特性
* 人们都想要简单、直接的语言表达：
```
   template<typename Container> void sort(Container&); // early
   void sort(Container&); // now
```
* 语言的谎言2：有效率的语言。实际上，人们要方便的语言，慢一些都行。绝大多数程序员甚至不知道怎么测性能。研究人员希望低效率的语言，这样他们就可以容易的发明优化和提升。对许多应用来说，我们要效率语言，但是不是对绝大多数应用，普适特性代价很高。
* 语言的谎言3: 我们需要写可依赖代码的语言，实际上，很多程序不能忍受为安全、可靠、性能带来的不便利性，学习新概念的兴趣也不大。实际很多程序员都不关注可依赖代码，只是他们的老板要求他们做他们就做，缺乏职业精神
* 语言的谎言4: 存在一个对所有人、所有场景都最好的语言，一个尺寸符合所有人。不存在所有人、所有应用都觉得合适、爽的

语言

### C++的标准化、社区及发展

* 语言的标准化：不能有单一公司对某个语言说了算。长期的语言稳定性是一个重要特性，需要一个语言标准委员会。对公司是中性的，对大多数的用户来说很重要，推动C++的语言发展和开发
* C++委员会通常有100人开会，200-300人在线，主要来自工业界。民主流程，一个公司一票，目标是协调和统一，$1280一年服务费。
语言委员会，增加复杂性、延迟、没有相关的技术review、保证稳定、没有确定方向
* C++在开发过程中，始终注意和c语言的兼容，是重要的问题，也是难受的负担。语言兼容性，是特性、有价值、代价很大、很难、很难去改正问题。
* 语言的互操作性：c linkage，需要c和C++共同工作，遵循“c优先”原则，“纯面向对象”简化。使用宏是语言设计中所显示

的无能。
* 社区：C++一直没有核心的社区，太多的”小王朝“， 大公司希望语言他们能自己拥有和控制（没有差异化，没法实现竞争力）

，C++的程序员还在不断增长中。
* 语言的特性存在是为特定的编程服务

### C++关键理念

* 资源定义为必须申请，然后释放的事物，显式或隐式，资源表现为一个对象，c语言的malloc和free，C++的new/free/malloc/delete，所有对象的指针，我们能够做且必须做好的是：所有的操作方式是统一的
* 资源的管理不应该是手动的，我们不想要泄漏，我们不想复杂的资源处理代码，资源不仅仅是内存，文件和线程句柄，资源应该

有一个句柄，句柄是一个良好定义且有效的抽象
* 所有的库容器包含他们的元素、其他的一些C++库管理其它资源，没有对内存资源的管理
* 在局部作用域内使用指针不是异常安全的，std::shared_ptr，std::unique_ptr是解决方案，或者更直接的，为啥不直接创建

变量，使用引用而不是指针对对象访问。
* 对变量是用move语义，避免内存拷贝，直接在原对象上操作。
* 为什么我们要用指针：表达ownership，引用资源，表达位置，传递大量数据，返回大量数组。这些情况都要避免，是不太好的

编程实践，而且有相关的解决方案。
* 语法归一性，C++和python看起来有了很大的一致性。
* C++是一个轻量级抽象语言。强大在于构造软件基础设施、资源受限应用，而且广泛实践的语言。

## 无继承的面向对象编程(object oriented programming without inheritance)

Dahl-Nygaard奖是面向对象领域的重要奖项，社区评选，授予该领域的重要贡献者，2015年授予C++设计和实现者Bjoune Stroutrap.
今天的题目是面向对象编程，如果我们去掉继承将会怎样？
* 面向对象编程传统定义：封装、运行时多态、继承。但是，我们真正想要的是啥？
* 我们讨论的语言是C++，静态类型、性能攸关或者资源约束应用、面向硬件、最小运行时。C++是成功的，1987 1.0发布到现在2015。
* 我们定义的面向对象是: 封装、多型、*组合*。我们不是反对继承，我们是定义另一种方式。
* 首先，这么做的好处是：减少间接访问、无须回复“失去”的数据和类型、......
* 对象现在简化为： 纯净地老数据(Plain Old Data)、简单类、容器、接口、句柄(handles)等
* 面向对象关键问题依然是：抽象（保持一般性、性能、静态类型安全）、资源管理（没有多余代价、没有泄漏）
* 现在看C++的一些设计:类、封装、接口、范型编程（宏系统，直到模版在1988年引入）、值和不变性(const关键字1981)
* 总要的概念是资源：资源是一个核心，它代表需要获取和释放的一种对象，资源可以是显式或者隐式，资源应该系统自身管理，

无须手动，资源不应该被泄漏
* C++资源包括容器、线程、锁、流、智能指针，不仅仅是内存。
* 智能指针，是资源管理的重要概念，它定义所有权的转移，定义转移构造器。智能指针包括share_ptr, unique_ptr, 如果你定义继承，你需要智能指针，智能指针就是资源安全的owner，使用智能指针来管理对象，你在使用新的C++工作。
* 回顾C++范型编程，早期使用宏。1987年1.0版到至今的一些目标：一般和灵活，0开销、良好定义接口。“3选2并不坏”，还不足够好，我为此关注和工作20年，新东西是concepts，现在已经在gcc分支上实现。
* 模版，C++98开始很成功，现在还是。stl容器，算法，... 而编译时刻的duck typing是比较坏的概念：模版元编程、错误消息提示不准、延迟bug的发现和纠正等，我们重点还是新概念concepts。
* Stepanov的C++ stl工作非常棒，提出了许多新的概念：vector, list, 元素类型，predicates, criteria, actions，算法，对灵活性和性能来说是非常重要的(essentials)。
* C++14的Concepts, 建立在duck typing不太好(调试困难、延迟bug)的前提下，我们需要为模版提供更好的接口，concept是类型和值上的predicate， 非常简单的想法，但是对设计来说影响非常大。
* Concept上引入后，错误处理更简单和快速。
* 重载是范型编程的骨架(backbone)，算法对类型抽象、函数模版定义各种实现。编译时刻在类型上dispatch，编译时刻在类型

属性上dispatch，
* Concepts不能继承、类型和concepts之间没有关联
* "Concepts"的实际需求：无运行时开销、最小的编译开销、在一般性上没有新的限制、和现有模版的顺滑集成、可以更好表达stl、可以和非范型编程更好集成。
* Concepts不是面向对象？ 没有关系，面向对象是重用、模块性、快速软件开发、...
* concept是基础的、有语义（不仅仅是文法)，我们已经concepts(Integral, forward iterator, Container, sequence...)

，好的concept有语义，能够找的类似的concepts，语义帮助好的设计。
```
template<typename T> concept Sortable = 
Sequence<T> 
&& Random_access<T>
&& Comparable<Value_Type<T>>

template <Sequence S, typename V>
  require Equality_comparable<Value_type<S>, V>
Iterator<S> Find(&S, V)
```
* 总结：继承不是必须的，简单和完备的资源管理是必须的，良好设计的接口是必须的，范型编程是传统oop强大补充
```
void draw_all(Container& c) 
   require Same_type<Value_type<Container> ,Shape *>
{
   for_each(c, [](Shape *p){ p->draw();});
}
```

## 物联网编程(Programming in the Large for the Internet of Things)

三星介绍的物联网编程特点。IoT介绍、IoT主要推动力，IoT编程面临的挑战。Internet的转型：搜索->移动->物联网。三星的IoT包括智能交通、智能医疗、智能家庭、智能连接。。。物联网时代已经到来。“宝马，接我”。智能家庭：用户修理场景，移动终端->修理人员用用户单打开客户门->修理结果可以实时给客户显示。智能空调调节，根据当前温湿度调节，对能源公司节省开销。智能健康监控，把你从危险中唤醒。2020年市场$2.8 Trillion， 50Billion设备（现在是10 Billion)。IoT的主要驱动力：智能设备、超连接、智能服务。智能设备包括传感器、物理调节器、处理器。IoT包含各种各样的设备、互联互通，不是为某一个设备、某一个协议编程。可扩展的架构和集成式开发环境，统一的sdk和生态系统。三星的解决方案tizen运行于各种设备，支持超连接（ipv6，设备、云、服务的连接，各种互操作性：自动发现、自动连接、互操作，需要统一的标准），支持*智能地*、*主动地*服务是非常重要的。比如，智能座椅能够根据外部气温调节座椅温度。

Open Interconnect Consortium(OIC):将服务和应用尽可能和连接分离。**设备->抽象->OIC->云** 层次

常规地开发、验证、维护周期对物联网来说可能是一个梦魇，主要是因为1. 设备太多，2. 动态的环境适应配置，3. 互操作可能造成信息安全和隐私问题，4. 设备需要能够指出设备在用户空间中的位置，或谁是boss，需要监控的设备太多。这些是物联网编程中的***不确定性***。

现在，我们需要后部署(post-deployment)，执行时刻智能和动态部署，空间环境发现和适应机制。而部署前测试和验证基本不可行，形式化方式，上下文建模。。。，大规模部署后监控变得非常有价值：大规模监控、隐私保护、定制化软件更新。

## V8引擎（Speed at a Price: The Evolution of V8 and the Challenges of Research in a Billion User VM）

   这篇报告很热，汇报厅大概能座100人，来了200人左右。报告是google工程师Ben Titzer做v8引擎相关优化的介绍，以及未来的几个方向。报告的几个观点：
* JS引擎的优化技术学术上的文章很好，效果非常棒；
* 竞争激烈的js引擎领域，工业界和学术界的关联很少；
* 工业界领先学术界的情况下，还是有一些遗留问题可以做学术研究的课题；
* 增量式的开发、产品开发的milestone限制、混乱的框架、严谨地不允许回归的测试理念限制了一些好想法的出现。
* 纯净的优化看上去很好，但是仅仅靠优化还是不够的
* 框架可以自顶向下设计，也可以自底向上逐步重构
* 内存管理的优化始终是jsvm设计的一个关键问题。
* 未知应用未tuning的特性开发和优化是工业界的难题  
* 选中反优化有时候是为了特定benchmark或者重要应用(比如gmail)不得不做出的妥协
* 动态语言开发中的稳态(stability)选择是个很困难的问题
* v8中的新工作：新框架TurboFan、对js的部分子集定义新模式(strong mode），SoundScript以及v8中gc的增强（闲时gc，并发gc, locality研究)

## llvm虚拟机技术(llvm for Javascript)
* 这个工作的背景、方法和具体实现
* 这个项目背后依托的是webkit.org，目标是实现并行分代gc,优化的jit, 动态类型推导。。。，2年前开始引擎设计。llint+baseline+dfg性能不错。优化的pipeline：parse and inline -> predict types -> optimize -> ***[lower, low-level optimise, select instructions , allocate registers]*** -> generate code quickly，llvm没有webkit abi, code patching, dynamic types, js optimisations, 不支持osr, gc的支持也很烂，编译很慢。那么webkit abi, code patching在llvm解决，dfg解决动态类型和js优化，最后3个不是问题。"garbage collection in LLVM incurs unacceptable overhead." 

Bartlett-style GC，堆上精确gc,栈上处理保守。Bartletee GCC,本地处理没有开销，编译器无须关注root， 外部指针容易解决， 调用可以内连gc指针。 patch point
```
llvm.patchpoint(%callee, %id, %size, %arg1, %arg2, %arg3, ...)
```
使用特殊寄存器解决。
ocr: fast call, slow call, OCR exit is tail-called version.

dfg和patch point是这个报告的核心技术，我们需要下来再做深入分析。

## Literate Programming(Program Wanted: Dead or Alive)

   这是google工程师Gilad Bracha的报告，他现在在从事Dart语言的设计，曾经参与了Java语言的制定，是smalltalk的主要作者，在面向对象领域他是一个活跃的研究人员。这个报告主要观点是程序语言分为2个流派，一个是lisp为代表的计算流派，它们面向机器，定义了编译型、解释型、静态、动态语言等各种概念，这些概念重要，但不是跟编程的人相关，而是面向机器的概念，引入这些概念越多，那么编程的人就会越糊涂，因为他需要学习更多的概念，有了更多的负担。Gilad提出了另外一个流派，literate programming, 编程人员本身是在写文本，他的主要思考是构建一个文本，表达他的观点，在表达观点的过程中，他可以使用程序来说明一些问题，这时候要求程序本身能够嵌入式的、快速的、可见的执行和验证，人们在表达这些程序的过程中就能够清晰的表达这些观点。他说这些事情其实20年前，他在Strongtalk，一个图形化的编程界面和显示语言就已经有了。Gilad在现场展示了一些Strongtalk的编程表达，可以清晰的看到api层次树可以表达为图形，并展开，人们在写文档的同时，就是在编程，印象深刻的一次展示。

## JVM上类java语言设计(Kotlin: Challenges in language design)

   这篇报告因为会议室有点混乱，错过了大部分，有点可惜。这篇报告的作者是Andrey Breslav，来自JetBeans公司，他们的目标是设计一个在jvm上运行的静态语言。我们听到的部分，java中null type的处理总是会产生异常，比较麻烦，有些时候我们清楚知道Java中某些字符串不会是NULL，那么我们可以定义一种新的类型String!，程序员告诉编译器String!的变量是不会null的，这时编译器就可以针对性的对String!做一些优化，同时为了考虑和Java String类的兼容，必须在接口处把String!降级成String，这样就可以实现和Java的互操作，提问的人很多，Andrey一一做出解答，核心还是一个平衡，在Kotlin内部可以优化实现，但是和Java兼容时牺牲效率保证接口完整性是非常重要的。整个报告显得因为提问的人多显得比较零碎。

## Akka模型扩展(Akka Typed: Between Session Types and The Actor Model)

   这篇报告主要是讲Scala的Session types和Actor模型，报告人Roland Kuhn是来自编程咨询公司Typesafe的高级工程师。这篇报告的主要观点是现在主流的是分布式计算领域，原子进程使用Actor模型构建对外交互的通道，总的计算过程中总会出现各个agent的行为不一致的情况，Roland创建了Akka模型，统一并验证交互中的行为。Roland提出了一个基于Actor模型的Akka模型类型系统，并展示了几个实例，可以用类型系统来约束几个程序的写法，并能证明几个场景中特定性质的成立。

##并发更新( Encapsulating replication, high concurrency and consistency with CRDTs)

   这篇报告还是在分布式计算领域，报告人Marc Shaprio来自INRIA的高级研究员。报告面临的问题是分布式计算领域，多数据中的数据同步主要手段是数据复制，这需要一种平衡：同步的一致性、数据复制量和可用性。如果全同步，那么速度慢、拷贝量巨大、中断业务，如果选择同步，速度快、拷贝量小、扩展性好，但是又会有不一致问题。Marc的工作是从理论上带来一种新的计算模型，能够选择同步，快速的同时又能保证一致性。这个理论叫做上下文无关数据拷贝类型 '''Conflict-Free Replicated Data Types (CRDTs).'''，理论可以证明是充分的。理论（类型）比较全而复杂，包括计数器、寄存器、集合、映射、图和序列等，Marc给出了更新的上下限、优化结果等。Marc的工作比较深，讲解占了很大一部分时间，而且都是非常理论的公式。但是提问的人还是很多，在问到最关键的问题，什么环境下更新和复制能保证整个备份的一致性时，Marc的解释是如果能够证明更新前状态能够保证一个性质，更新后状态能保证另一个性质，那么可以证明更新时安全的，系统在某个性质上是一致的，最难的问题就是如何找这个性质。
