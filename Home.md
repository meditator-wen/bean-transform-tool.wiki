# 基于字节码技术的多模式Bean转换通用工具
##  1 背景
&emsp;在面向对象的编程语言中经常会碰到bean 转换的应用场景。比如，java 软件体系中无论是MVC式的三层架构,还是DDD领域驱动式的架构。总会有各种DTO、DO、PO、VO之间的转换需求，又或者在软件平台对外接口实体向内层算法库（和平台基于同一语言开发）传递时，两层之间的对象实体参数由于各种原因无法完全一致，需要做对象协议转换等场景。最常用的是Manual的方式对象字段重新转换赋值，这种方式效率最高，占用的内存开销最小，但是这种方法也有致命弱点，不具有抽象性、通用性，换一种场景则需要重新硬编码，耗费时间、人力，如果是字段数很少的实体赋值转换建议采用这种方式，如果字段很多或者需要完成任意类型转换，这种弊端就凸显出来了。因此，需要实现一种多模式Bean转换通用工具可以让编程人员从这类繁琐、枯燥、容易出错且无创造性的工作中解放出来，提高自动化程度和编程效率。  

## 2 现状
&emsp;既然这类工具应用需求旺盛，必然会有各路大神出来贡献自己的成果，开源世界里有spring，oracle，Apache等社群、公司或者个人贡献的bean copy框架。 运行模式大体分为三类：一类是运行期 反射调用set/get 或者是直接对成员变量赋值 。 该方式通过invoke执行赋值，实现时一般会采用beanutil, Javassist等开源库。这类的代表：Dozer,ModelMaper；第二类是通过代码动态生成转换程序源码，然后调用编译器动态生成set/get代码的class文件 ，在运行时直接调用该class文件。该方式实际上扔会存在set/get代码，只是不需要自己写了。 这类的代表：MapStruct、Selma、Orika；第三种是运行时动态生成get/set 字节码类，通过自定义类加载器运行。代表工具是cglib 的BeanCopier。
这些通用工具在功能、性能、使用便捷性功能拓展性等维度上各有千秋。下图是常用转换框架思维导图。


![bean 转换框架总结](https://img-blog.csdnimg.cn/7e9226b38277421b87a516a2514b0802.jpg?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)


**github 上有人对比了不同bean转换工具之间的性能，链接如下**
[ https://github.com/arey/java-object-mapper-benchmark](https://github.com/arey/java-object-mapper-benchmark)


![bean转换工具性能对比](https://img-blog.csdnimg.cn/5d63f88b3e574ee1847f97f6f5b740b0.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)

&emsp;从上面可以看出MapStruct和Selma 性能和Manual 方式调用get set 效率大体相当。MapStruct和Selma都是基于JSR 269的Java注解处理器实现的（*以下博客链接对这块讲解比较详细*）。

[[https://liuyehcf.github.io/2018/02/02/Java-JSR-269-%E6%8F%92%E5%85%A5%E5%BC%8F%E6%B3%A8%E8%A7%A3%E5%A4%84%E7%90%86%E5%99%A8]](https://liuyehcf.github.io/2018/02/02/Java-JSR-269-%E6%8F%92%E5%85%A5%E5%BC%8F%E6%B3%A8%E8%A7%A3%E5%A4%84%E7%90%86%E5%99%A8)
 MapStruct和Selma 用户文档完善，官网链接如下：

[mapstruct.org](https://mapstruct.org/?spm=a2c6h.12873639.0.0.2ae510f6spNgwh)

[selma-java.org](http://www.selma-java.org/?spm=a2c6h.12873639.0.0.2ae510f6spNgwh)

&emsp; MapStruct需要预先定义一个映射器接口，声明任何需要映射的方法，拓展性很强。在编译过程中，MapStruct将生成该接口的实现。此实现使用纯Java的方法调用源对象和目标对象之间进行映射，并非Java反射机制。换言之，他根据接口定义生成我们原本需要手动实现的bean 转换的java  源代码。使用时需要重新编译java 文件到字节码文件（Java源码编译过程：分析和输入到符号表-> 解处->语义分析和生成class文件）<u>这也就意味着无法在运行时动态生成转换类，灵活性降低。</u>对于集合类或者Map类，MapStruct框架也可自动生成转换代码，深拷贝还是浅拷贝取决于用户注解配置。使用方法示例如下：mappingControl = DeepClone.class 是指定深拷贝模式，不指定则默认浅拷贝，浅拷贝时集合类是底层是调用Array 的copy 方法。如果是深拷贝模式，MapStruct框架会生成集合遍历代码，集合中元素如果是引用类型会生成引用类型转换代码，层层转换，深度拷贝。

```java
@Mapper(mappingControl = DeepClone.class)
public interface MapperStructConvert {
     MapperStructConvert INSTANCE = Mappers.getMapper(MapperStructConvert.class);

    CopyTo transform(CopyFrom from);
}
```

不过从使用情况来看，深拷贝模式下，对集合类拷贝的限制比较多，不支持多层嵌套集合类深拷贝，而且要求源字段和目标字段集合类型严格一致，比如List 到Set 或者List 到Dquene 情况下无法自动转换，编译会报错，需要用户手动实现，场景兼容性略有不足。比如以下两个字段
目标类字段
```java
 private Set<Inner> innerSet;
```
源类字段

```java
  private List<Inner> innerSet;
```
这两个字段mapStruct 自动忽略，不做转换。
或者以下字段，编译会报错。
源类字段：
```java
    private Set<List<List<Integer>>> threeNestList;
```
目标类字段：

```java
  private List<List<List<Double>>> threeNestList=new ArrayList<>();
```
```java
Error:(20, 12) java: Can't map property "List<List<List<Double>>> threeNestList" to "Set<List<List<Integer>>> threeNestList". Consider to declare/implement a mapping method: "Set<List<List<Integer>>> map(List<List<List<Double>>> value)".
```
 mapstruct 也无法自动转换多层嵌套集合类，无法编译通过。总之，对于单层异类集合、Map或者是有多层集合、Map等特殊场景，MapSturt 框架都无法自动转换。
  &emsp; Selma 和MapStruct 类似，也需要预先定义一个映射器接口。使用方法：
  

```java
@Mapper
public interface SelmaMapper {
    // This will build a fresh new OrderDto
    CopyTo  asCopyTo(CopyFrom  in);

}
```
不过

```java
Error:java: Failed to generate mapping method for type double to int not supported on bean.transform.unittest.jmhtest.selma.SelmaMapper.asCopyTo(bean.transform.unittest.jmhtest.CopyFrom) !
  --> Add a custom mapper or 'withIgnoreFields' on @Mapper or @Maps to fix this ! If you think this a Bug in Selma please report issue here [https://github.com/xebia-france/selma/issues].
Error:java: Mapping field innerarray from source bean bean.transform.unittest.jmhtest.CopyFrom, setter for field innerarray is missing in destination bean bean.transform.unittest.jmhtest.CopyTo !
   --> Add @Mapper(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.innerarray") / @Maps(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.innerarray") to mapper interface / method or add missing getter or specify corresponding @Field to customize field to field mapping
Error:java: Mapping field innerdoublelist from source bean bean.transform.unittest.jmhtest.CopyFrom, setter for field innerdoublelist is missing in destination bean bean.transform.unittest.jmhtest.CopyTo !
   --> Add @Mapper(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.innerdoublelist") / @Maps(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.innerdoublelist") to mapper interface / method or add missing getter or specify corresponding @Field to customize field to field mapping
Error:java: Mapping field nestarray from source bean bean.transform.unittest.jmhtest.CopyFrom, setter for field nestarray is missing in destination bean bean.transform.unittest.jmhtest.CopyTo !
   --> Add @Mapper(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.nestarray") / @Maps(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.nestarray") to mapper interface / method or add missing getter or specify corresponding @Field to customize field to field mapping
Error:java: Mapping field nestlist from source bean bean.transform.unittest.jmhtest.CopyFrom, setter for field nestlist is missing in destination bean bean.transform.unittest.jmhtest.CopyTo !
   --> Add @Mapper(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.nestlist") / @Maps(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.nestlist") to mapper interface / method or add missing getter or specify corresponding @Field to customize field to field mapping
Error:java: Mapping field threenestlist from source bean bean.transform.unittest.jmhtest.CopyFrom, setter for field threenestlist is missing in destination bean bean.transform.unittest.jmhtest.CopyTo !
   --> Add @Mapper(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.threenestlist") / @Maps(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.threenestlist") to mapper interface / method or add missing getter or specify corresponding @Field to customize field to field mapping
Error:java: setter for field datefiled from destination bean bean.transform.unittest.jmhtest.CopyTo has no getter in source bean bean.transform.unittest.jmhtest.CopyFrom !
   --> Add @Mapper(withIgnoreFields="bean.transform.unittest.jmhtest.CopyTo.datefiled") / @Maps(withIgnoreFields="bean.transform.unittest.jmhtest.CopyTo.datefiled") to mapper interface / method or add missing setter or specify corresponding @Field to customize field to field mapping
Error:(16, 13) java: Mapping field datefield from source bean bean.transform.unittest.jmhtest.CopyFrom, setter for field datefield is missing in destination bean bean.transform.unittest.jmhtest.CopyTo !
   --> Add @Mapper(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.datefield") / @Maps(withIgnoreFields="bean.transform.unittest.jmhtest.CopyFrom.datefield") to mapper interface / method or add missing getter or specify corresponding @Field to customize field to field mapping
```

 &emsp; 这篇报告中未对比cglib 的BeanCopier, 这款基于cglib 动态代理（内部使用字节码生成技术）的工具性能也非常好，使用非常便捷，效率上和Manual 方式的效率相当。<u>不过这个工具功能上有不足，对引用类型，BeanCopier直接赋值，意味着对自定义嵌套类、数组、集合类或者Map类等引用类型共享数据单元，会导致数据相互影响，而且对数组、集合类或者Map 类的内部元素一概不作转换处理，这点是相当粗暴的。MapStruct在这一功能点上是比BeanCopier更加实用的。而且原始类型、包装类型 之间不能自动化转换，还有不同名称字段也无法自动转换</u>。由于它内部也是基于字节码生成方式来处理的，字节码生成过程对以上问题的处理比较难，在代码框架结构设计是个挑战。好在可以继承它的Convert 接口自定义实现深拷贝。当然，前面提到的原始类型、包装类型不能自动互转问题如果也通过自定义Convert 实现那就麻烦了。也就是说大部分场景下使用BeanCopier都无法自动实现深拷贝，都需要用户定制实现。自动化程度略低。所以如果使用cglib 的BeanCopier ，建议还是同名同类型且字段是是基础类型的场景（ps:场景兼容性不是很强）。
&emsp; spring 和apache的 BeansUtils 基于java反射实现，可以实现深拷贝，<u>由于反射效率比较低，在大数据量场景且对性能有较高要求选用这两款工具会导致应用的整体性能下降，因此使用时需要慎重考虑。</u>
## 3 自研工具
&emsp; 综上分析，各类开源工具各有差异，用户可根据场景自行选用。为了在功能、性能、使用便捷性、拓展性四个维度都能够有较为满意的效果，决定自研一款bean 转换工具。
### 3.1 需求分析

工具需求分析如下：

 1. 对应用代码侵入性低，使用方便，开箱即用。
 2. 支持深拷贝和浅拷贝两种模式，运行效率高，与Manual 方式性能接近。
 3.  支持不同基础类型，包装类型之间的转换
 4. 支持用户自定义转换方式，通过注解方式配置。
 5.  如果目标类字段和源类字段是Collection 或者Map类型（可以多层嵌套），对应的内部元素类类型一致或者类型不一致情况均可实现自动化转换，且是深拷贝模式，前提是内部元素类的字段可以对应，对应规格可自定义。比如  `Set<List<...List<SetElement>...>>` 类型 到 `List<List...<List<ListElement>...>>` 转换
 6.  在自动转换模式下可实现N维常规数组类型互转，或者N常规数组类与N层Collection 集合类互转，且能实现深拷贝
 7.  复杂类型，比如泛型类型变量、通配泛型、泛型数组、参数化泛型（Collection 或者Map 也是参数化泛型中的一类特例）**自动换转换**比较复杂（非自动换转换比如用户自定义转换方式可解决，但需要人工实现部分编码，使用便携度降低），工具框架可先实现部分复杂类型转换，框架需具备拓展接口，可集成第三方开发者实现类。
 8. 转换工具类可动态加载，最好无需编译即可运行
 第五、第六点目前开源的工具框架基本不支持或者支持程度不高，无法适配大多数应用场景。
### 3.1技术选型
&emsp; 实现方式和现有开源框架中三种方式类似，java Reflection 是最容易想到也最便于实现的方式。但Reflection 是重量级类，执行效率一般，在性能要求很高的场景不适用。其次是像MapStruct 工具框架那样，基于需要转换的类meta 信息 自动生成java 源代码文件，并调用JavaCompiler 编译后生成字节码文件并加载运行。这种方式生成的转换类执行效率很高，实现难度上比java Reflection 要难一些，毕竟要通过代码编写代码需要精心编码文本文件，对符号和关键字的处理比较棘手，不过这种方式还需要每次编译，无法满足上述第七点描述的“动态加载、无需编译”需求，当然这个需求优先级不高，属于锦上添花功能，可弱化。第三种方式，也是基于JVM 体系的编程语言所能做到的最快速同时也最难处理的终极方式，即，编写字节码文件方式，直接操作虚拟机指令完成功能。生成的文件就是可执行的class 文件。为什么说这种是JVM 体系的编程语言所能做到的终极方式？实际上直接写汇编语言文件才算是终极方式（这年头也不会再有人玩机器语言了吧，如果还有的话那可以用不疯魔不成活来形容这类人），但是对于JVM 体系的语言来说，虚拟机运行的基本文件就是class 字节码文件，上层用户无法使用更底层的汇编代码放在虚拟机上执行。
本工具实现采用第三种方式，优点不必多说，缺点就是实现难度比较大，需要熟悉JVM 标准规范和指令集，而且代码结构设计很复杂，尤其是深度映射拷贝场景下，编写字节码指令复杂度很高。此外，代码是运行时动态生成、动态加载，调试不方便。
确立这种方式后还需要选择一款可编写字节码的框架，目前主流的有两种Javassist和ASM,二者对比如下：
 1. Javassist源代码级API比ASM中实际的字节码操作更容易使用
 2. Javassist在复杂的字节码级操作上提供了更高级别的抽象层。Javassist源代码级API只需要很少的字节码知识，甚至不需要任何实际字节码知识，因此实现起来更容易。
 3. Javassist使用反射机制，这使得它比运行时使用Classworking技术的ASM慢。
总的来说ASM比Javassist快得多，并且提供了更好的性能。Javassist使用Java源代码的简化版本，然后将其编译成字节码。这使得Javassist非常容易使用，但是它也将字节码的使用限制在Javassist源代码的限制之内。
要追求性能最高，灵活度最高，优先选择ASM 来实现转换工具。关于ASM，最早可追溯到在2002年的时候，Eric Bruneton、Romain Lenglet和Thierry Coupaye发表了一篇论文，名为：
[《 ASM: a code manipulation tool to implement adaptable systems》](https://lsieun.github.io/assets/pdf/asm-eng.pdf)。在这篇文章当中，他们提出了ASM的设计思路。论文摘要如下，详情可点击链接查看论文PDF文件。
![ASM 摘要](https://img-blog.csdnimg.cn/8c2937c8fba84f7da0e67eb033135981.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)
### 3.4 设计与实现

#### 3.4.1  基础知识
&emsp;工具实现采用ASM 实现字节码文件编写，涉及java虚拟机字节码规范，虚拟机指令以及ASM 框架API。关于java虚拟机字节码规范，可参考oracle JVM官方描述：
[https://docs.oracle.com/javase/specs/jvms/se14/html/jvms-2.html#jvms-2.1](https://docs.oracle.com/javase/specs/jvms/se14/html/jvms-2.html#jvms-2.1)
工具要创建类文件需要按照这个规范来实现。以下是class 文件格式（采用类似于C 结构体的描述形式）。具体解释请查看官方说明。
```c
ClassFile {
    u4             magic;
    u2             minor_version;
    u2             major_version;
    u2             constant_pool_count;
    cp_info        constant_pool[constant_pool_count-1];
    u2             access_flags;
    u2             this_class;
    u2             super_class;
    u2             interfaces_count;
    u2             interfaces[interfaces_count];
    u2             fields_count;
    field_info     fields[fields_count];
    u2             methods_count;
    method_info    methods[methods_count];
    u2             attributes_count;
    attribute_info attributes[attributes_count];
}
```
&emsp;另外一块就是方法体所需要的字节码指令集合，逻辑的实现需要通过字节码指令来实现。官方描述：
*<u>A Java Virtual Machine instruction consists of a one-byte opcode specifying the operation to be performed, followed by zero or more operands supplying arguments or data that are used by the operation. Many instructions have no operands and consist only of an opcode</u>*
java 指令集是基于栈结构的（Instruction Set Architecture， ISA）。和汇编（基于寄存器）的指令有些差异。栈结构指令主要的优点就是可移植高，代码相对更加紧凑（字节码中每个字节就对应一条指令，而多地址指令集中还需要存放参数），编译器实现更加简单（不需要考虑空间分配的问题，所需空间都在栈上操作）。缺点是完成相同功能的指令数量一般会比寄存器架构多，略微比较慢。但就目前硬件的性能而言，这种性能差异几乎可忽略。
JVM 指令系统官方说明文档链接如下：
[https://docs.oracle.com/javase/specs/jvms/se14/html/jvms-2.html#jvms-2.11.1-220](https://docs.oracle.com/javase/specs/jvms/se14/html/jvms-2.html#jvms-2.11.1-220)
比如常用的Type support in the Java Virtual Machine instruction set 如下，其他的比如**方法调用指令、异常处理指令，同步指令，分支跳转指令、对象创建指令、栈管理指令**等官方文档均由说明。


![Type support in the Java Virtual Machine instruction set](https://img-blog.csdnimg.cn/b50df95e40d040169031e79d56ad48be.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_19,color_FFFFFF,t_70,g_se,x_16#pic_center)


&emsp;最后一块本工具涉及的知识是ASM 框架。ASM 框架有Core API和Tree API，本工具使用Core API，二者差异类似于xml  SAX 和DOM API。需要学习研究的可查看看官网文档链接：
[https://asm.ow2.io/asm4-guide.pdf](https://asm.ow2.io/asm4-guide.pdf)）
 Core API 主要类图结构如下：


 ![ASM core Api 类图结构](https://img-blog.csdnimg.cn/fa09b923ec45417caaafaa693ff5fb2c.jpg?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)
 

&emsp;以上简要描述了本工具所涉及的理论知识体系和相应的操作框架。限于篇幅，本文不做展开描述。有兴趣者可自行查阅资料学习研究。
 
 #### 3.4.1  框架设计
 &emsp;  本工具设计上分为三层。工具框架设计图如下：  

![框架设计](https://img-blog.csdnimg.cn/1e4a43736f844fa090f04888173c2d38.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)
   
   
 &emsp; 底层模块实现解析以及类加载功能。类元解析子模块完成Bean 实体类字段、注解的反射处理，获取字段信息以及其他的用户注解配置信息。配置处理子模块负责解析工具包中指定的环境变量值，包括生成类是否写入到本地文件，生成类缓存空间阈值等信息。自定义类加载器子模块也是工具包的底层模块，负责加载动态生成的类信息，加载器可缓存生成类Class byte数组，避免重复生成类元信息，提高效率。
  &emsp; 中间层是本工具核心层。通过ClassWriter 依次生成转换类的类名信息、继承接口，方法体申明、字段申明等，转换方法的字节码通过MethodVisitor根据解析的Bean 类信息生成对应的转换指令。java 字段的Type包含五大类: 常规Class类型，参数化泛型、类型变量、泛型数组、通配泛型等。在自动转换模式下，其两两排序组合共有25种。实体类中参数化泛型、类型变量、泛型数组、通配泛型使用情况很少，因此这几类建议用户引入工具包后在工程代码中继承工具包中的拓展类接口实现转换，第三方开发者也可以自行开发转换策略注册到上下文环境中，在github 中提交。源类字段以及目标类字段均为常规Class类型的情况框架可自动化处理转换。<u>常规Class类型也包括多种情况。包括数组类、N层Map类、N层Collection 类、自定义实体类、原始类型、包装类型、其他第三方定义类型（比如jdk 内部定义的Class类型）。</u>,**排序组合后任意两种之间的转换逻辑代码均有差异。抽象共性逻辑，创建几种通用的转换方法字节码生成策略，任意两类之间的转换代码便可通过几种抽象转换策略的组合来实现。**Bean转换类及其方法体代码生成后通过自定义类加载器加载，反射生成转换类对象，并完成对象字段赋值。这里所说的转换类的字段值实际上也是转换类对象，取决于Bean 实体中字段类型，如果是原始类型、包装类型，转换类方法体内部自行处理，如果是数组类、N层Map类、N层Collection 类、自定义实体类、其他第三方定义类型等，递归生成相应字段的转换类存储于字段中，在转换类方法体中调用内部递归生成的转换类方法实现以上复杂类型的转换。这种设计可提高复用性，递归生成的转换类在其他同类场景中可直接使用。
    &emsp; 最上层时用户接口层，有多个重载静态方法可调用，用户自行选择，浅拷贝或者深拷贝模式也可通过参数设置，使用便捷。

 
  #####  3.4.1  技术难点
  
 &emsp; 数组类、N层Map类、N层Collection 类 的深拷贝模式下需要层层创建并遍历原始数据依次赋值，Map 和Colection 实际上属于参数化类型，泛型实参还可以是其他任意类型或者嵌套，比如：`Map<String, Map<String,List Inner>>>` ，这些场景的转换代码本身也比较复杂，而且需要通过字节码的方式实现，其难度又增加不少。字段类型是Map 或者Collection 等接口或者子接口，子抽象类时，需要找到对应的实现类才可通过new 指令实例化。实例化时需要考虑扩容带来的效率影响，初始容量要依据需要转换的对象元素数量来设置。
 &emsp;  其次，以上类型的排序组合后转换逻辑代码虽有差异还是有共性逻辑。如果每种都去实现转换，势必会有大量的分支判断和重复要逻辑。如何抽象几类共性逻辑并创建几种通用的转换方法字节码生成策略，使任意两类之间的转换代码可通过几种抽象转换策略的组合来实现？需要制定基础策略模式，同时策略模式的选择要和具体转换逻辑解耦分离，提高扩展性，这也是一个难点。
  &emsp;  九种原始类型：` int long double float boolean short char String byte`和8种包装类型 `Integer Long Double Float Boolean Short Byte` 共17种。 两两之间的排序组合有A^2^~17~ 种。原始类型之间需要强转，包装类型需要拆箱或装箱。这些通过java 硬编码处理其实不算复杂，但基础类型转换的虚拟机指令并不简单，我们编程后的代码通过编译器处理后内部的字节码指令自动生成了，可以说编译器给我们承担了大部分工作，简化了我们编程难度。但是写字节码指令方式却需要精细处理各种转换指令。比如，原始类字段`double d=5.0 `，转换成目标类字段`byte b`。编写源代码时只需要强转语句即可：`b=(byte)d`, 但是基础类型转换只有特定指令，有些可以一步到位，有些需要两步。如下图所示。
 
  ![原始类型转换指令](https://img-blog.csdnimg.cn/8c4c186fdcd7492887aa3eac9d6a5748.png#pic_center)

 因此以上转换需要两步转换`d2i, i2b `。这就意味着需要判别转换类型生成对应转换指令序列。此外，包装类的装箱和拆箱指令也需要依次处理。最繁琐的就是 包装类到到非对应原始类的转换，比如：``Double d=5.0   byte b``, 先执行拆箱函数指令生成 `double` 型操作数，再调用原始类的转换指令。总之以上每类转换情况如果通过字节码指令实现都需要精细化处理，判断分支必然非常庞大。因此也需要抽象提炼以上各类情况，生成几种基础转换语句，然后通过基础转换的动态组合来实现。
 
 ##### 3.4.2  代码实现
 &emsp;  代码类图结构如下所示。最底下类对应基础层，TransformUtilGenerate对应用户接口层，其他为中间层实现类。**github源码链接：
 [https://github.com/meditator-wen/bean-transform-tool](https://github.com/meditator-wen/bean-transform-tool)**


![类UML图](https://img-blog.csdnimg.cn/582c6c583e19457c8be105bef8f8e2d1.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)



上图中最底下一层是框架基础模块实现类，包括工具定义的注解类、Class解析类、自定义类加载器、系统配置解析等。这里重点说下注解类，用户引入工具包后可在对应的实体类字段中添加BeanFieldInfo设置注解属性，工具框架自动解析用户注解配置，直接影响转换类的方法体字节码生成策略。具体注解项注释如下。有些属性之间有逻辑优先级。使用方法参见使用示例。

```java
/**
 * @Classname SourceBeanField
 * @Description
 * 
 * userExtend 标注是否用户自定义转换，默认为false
 * autoTransform  标注是否自动转换
 * extensionObjectTransformImplClass 自定义转换实现类名称，继承ExtensionObjectTransform接口
 * getFunctionName  字段对应的get 方法名，如果不设置，
 * 默认值是 前缀get+字段名称首字母大写+字段名称除首字母外其他字符,
 * 如果是boolean 型，默认前缀是is， 不是get(idea 生成boolean get方法的默认规则)
 *  setFunctionName  字段对应的set 方法名，如果不设置，
 *  默认值是 set+字段名称首字母大写+字段名称除首字母外其他字符
 *  sourceFieldName  本类字段对应的源类字段名称，在字段名不一致的情况下需要制定，默认源类字段和本类字段同名
 *  description   字段描述信息
 * @Date 2021/9/13 22:54
 * @Created by wen wang
 */
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface BeanFieldInfo {
    boolean userExtend() default false;
    boolean autoTransform() default true;
    String extensionObjectTransformImplClass() default "";
    String getFunctionName() default "";
    String setFunctionName() default "";
    String sourceFieldName() default "";
    String description() default "";

}
```

核心层
![在这里插入图片描述](https://img-blog.csdnimg.cn/e8b5f18d0ce94b06801f3fd91e50df2c.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)


## 4  开源框架对比测试
### 4.1 功能测试

### 4.2 性能对比测试
&emsp;  选取三种主流Bean 转换工具，包括 org.springframework.beans.BeanUtils、fr.xebia.extras.selma、org.mapstruct，实现一种get/set 硬编码转换方式，以及自研的BeanTransform工具，一共五种方式。apache 的BeanUtils 性能太差，不具有对比性。net.sf.cglib.beans.BeanCopier  虽然效率也很高，但是只能实现浅拷贝，也不具有对比性。get/set 硬编码转换方式，即，Manual 方式，是理论上性能最高的方式。可作为对照组，与之越接近，性能越好。
&emsp;  需要转换的实体类BeanTo BeanFrom 以及内部嵌套类关系图如下：


![实体类结构](https://img-blog.csdnimg.cn/d19262fcb24f49b9bc93913d436c81cf.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_14,color_FFFFFF,t_70,g_se,x_16#pic_center)
&emsp;实体类中源类字段和目标类字段名称和类型可以不一致，字段名称不一致时以上工具框架均可通过各自的注解指定字段名映射关系。类型不一致时，各自框架可以自动转换能力略有不同，这个在功能测试对比中会详细说明。

JMH 测试类如下：

```java
@BenchmarkMode({Mode.Throughput}) 
@OutputTimeUnit(TimeUnit.SECONDS) // 指定输出的耗时时长的单位
@Warmup(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 50, time = 5, timeUnit = TimeUnit.SECONDS)
@Fork(1)
@Threads(1)
@State(Scope.Benchmark)
public class Jmh {
    BeanTransform beanTransFormsHandler = null;
    Manual manual = new Manual();
    MapperStructConvert mapperStructConvert = MapperStructConvert.INSTANCE;
    //Get SelmaMapper
    SelmaMapper selmaMapper = Selma.builder(SelmaMapper.class).build();
    public Jmh() {
        try {
            beanTransFormsHandler = TransformUtilGenerate.generate(BeanFrom.class, BeanTo.class, true, true, null);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    BeanFrom from = createCopyFrom();
    @Benchmark
    public void benchMarkMapStruct() throws Exception {
        BeanTo beanTo4 = new BeanTo();
        beanTo4 = mapperStructConvert.transform(from);
    }
    @Benchmark
    public void benchMarkSpringBeanUtils() throws Exception {
        BeanTo beanTo3 = new BeanTo();
        org.springframework.beans.BeanUtils.copyProperties(from, beanTo3);
    }
    @Benchmark
    public void benchMarkBeanTransformsHandler() throws Exception {
        BeanTo beanTo2 = beanTransFormsHandler.beanTransform(BeanFrom.class,
                from,
                BeanTo.class);
    }
    @Benchmark
    public void benchMarkBeanManual() throws Exception {
        BeanTo manualCopy = manual.transformManual(from);
    }
    @Benchmark
    public void benchMarkSelmaMapper() throws Exception {

        BeanTo selmaCopy = selmaMapper.asCopyTo(from);
    }

    public static void main(String[] args) throws RunnerException {
        //String[] args
        //String[] args
        String docPath = System.getProperty("user.dir")+File.separator+"doc"+File.separator+"benchMarkTest.log";;
        System.out.println("jmh test output path: "+docPath);
        Options options = new OptionsBuilder()
                .include(Jmh.class.getSimpleName())
                .output(docPath)
                .build();
        new Runner(options).run();
    }
}
```

预热模式下，迭代50次，吞吐量测试结果对比图如下所示。**当然，不同测试实体类，不同的jmh 测试参数等情况，测试结果会有不同。比如实体类中只有少量基础类型字段，无集合或者Map字段，所有转换框架的吞吐量会按比例线性增长。而且fr.xebia.extras.selma、manual，自研beanTransform 三种的转换效率均值差异以及方差更小。但总体趋势大体类似。**
![Bean映射转换框架性能对比](https://img-blog.csdnimg.cn/4f6fb2440ec94843bd8fe0afb4d5bd97.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)
JMH Benchmark  得分率如下，Error表示的是99.9% 置信区间的浮动值， CI (99.9%)。

```groovy

Benchmark                            Mode  Cnt        Score        Error  Units
Jmh.benchMarkBeanManual             thrpt   50  6374588.507 ± 133766.011  ops/s
Jmh.benchMarkBeanTransformsHandler  thrpt   50  5969898.616 ±  97995.781  ops/s
Jmh.benchMarkMapStruct              thrpt   50  4502437.317 ±  78404.336  ops/s
Jmh.benchMarkSelmaMapper            thrpt   50  6254532.308 ±  66850.638  ops/s
Jmh.benchMarkSpringBeanUtils        thrpt   50   442390.049 ±   7501.901  ops/s

```
置信区间简化版计算公式如下，假设正态分布。
```groovy
If (n>=30),
CI = x ± Zα/2 × (σ/√n)
If (n<30),
CI = x ± tα/2 × (σ/√n)
这里,
  x =平均值
  σ = 标准偏差
  α = 1 - (置信水平 /100)
  Zα/2 = Z-表中的值
  tα/2 = t-表中的值
  CI = 置信区间.
```


![性能均值对比](https://img-blog.csdnimg.cn/ef5bc6d269de4dbc8af6a66be9a2938b.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAd2VueWlraW5n,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)


&emsp;  从结果来看manual  方式效率最高，原则上达到理论上限，其次是 fr.xebia.extras.selma， 均值略高于自研beanTransform  4.7%。 总体来看效率无明显差异。 自研beanTransform 高于spring beanutil  13倍以上，比mapStruct 高出 32.59%。
## 4  结语


 


