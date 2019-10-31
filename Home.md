## 如何选用集合?  
主要根据集合的特点来选用，比如我们需要根据键值获取到元素值时就选用Map接口下的集合，需要排序时选择TreeMap,不需要排序时就选择HashMap,需要保证线程安全就选用ConcurrentHashMap.当我们只需要存放元素值时，就选择实现Collection接口的集合，需要保证元素唯一时选择实现Set接口的集合比如TreeSet或HashSet，不需要就选择实现List接口的比如ArrayList或LinkedList，然后再根据实现这些接口的集合的特点来选用。

## 如何选择线程数量?  
CPU个数C，计算时间所占比重P(0<P<1).  
那么估算的线程数量T=C/P  
当p<0.2时，建议选取一个定值直接座位C的系数计算T。例如p=0.2；建议t=5c  
c也不是固定的CPU个数，而是给分配线程使用的CPU个数  
## 几个线程，访问同一个东西，怎么保证安全?  
同步代码块  
同步方法  
同步锁-锁机制lock  
确保线程安全的方法：竞争与原子操作，同步与锁，可重入，过度优化  
## spring几个特点  
核心容器：核心容器的主要组件是BeanFactory，他是工厂模式的实现。  
BeanFactory使用控制反转，将应用程序的配置和依赖性与实际的应用分离开。  
spring上下文：一个向spring框架提供上下文信息的配置文件。  
springAOP：面相切面  
springDAO：jdbc dao抽象层，可以用来管理异常处理和不同的数据库抛出错误信息，降低异常代码量  
springORM：hibernate，mybatis等orm框架  
springweb：为基于web的应用程序提供上下文  
springmvc：
## 注解(annotation)  
就是JAVA提供了一种元程序中得元素关联任何信息或者任何元数据(metadata)得途径和方法。  
annotation是一个接口，程序可以通过反射来获取指定程序元素得annotation对象，  
然后通过annotation对象来获取注解里面得元数据。  
jdk5.0后引入，可以用来创建文档，跟踪代码中得依赖等  
annotation就像修饰符一样被使用  
annotation得成员在annotation类型中以无参方法得形式被申明。其中方法名和返回值定义了该成员得名字和类型。  
允许声明任何annotation成员的默认值：一个annotation可以将name=value对作为没有定义默认值得annotation成员得值，也可以使用name=value来覆盖其他成员的默认值  
annotation不能影响程序代码的执行，无论增加，删除annotation，代码始终如一的执行。  
定义注解和使用注解都很容易，关键还是要处理注解。(如果没有处理注解的方法，那么注解就仅仅相当于注释)  
获取注解前，我们要先获取注解作用的target(class，constructor，field，method，package)运行时注解可以通过java.lang.reflect包下的反射API运行时获取。  
## 排序  
冒泡，选择，插入 n2  
堆，归并，快排  nlogn
## 数据库优化  
1：构造表结构的时候就开始考虑每一个字段的长度，类型  
2：查询的时候超过1000不要用in  
3：不要查询没有用的字段  
4：建立索引  
5：行数超过500w或者容量超过2G，分库分表  
6：精致超过三个join  
7：少用like  
8：尽量吧一些复制的逻辑操作放在代码层完成  
9：可以使用explain查看查询效率  
10：尽量避免全表查询




