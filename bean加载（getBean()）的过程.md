1、查看缓存中是否存在这个bean，如果存在跳到第 步，如果不存在，第二步
2、检查，如果需要get的bean是一个原型bean，并且存在循环依赖，就直接抛出异常。如果不是这种情况，继续下一步
3、如果这个beanFactory中不含有指定beanname的beanDifinition就去父容器中找（父容器存在的情况下）
4、得到对应beanname的RootBeanDifinition,首先检查这个bean的依赖，如果有依赖，先递归加载他的依赖
5、判断是单例bean还是原型bean，不同的scope进入不同的创建逻辑，开始创建bean
    5.1单例bean的创建过程：1 singletonObjects缓存中获取，有的话返回，没有的话继续下一步 2 记录bean的加载状态，表示这个bean正在创建，便于对循环依赖的检测 3通过ObjectFactory的getObject()方法实例化bean 4、移除bean正在加载的状态 5、将bean实例加入缓存，删除加载bean过程中所记录的各种辅助状态
        5.1.3getObject()的过程就是调用createBean()方法：1获取bean的class对象 2 对overrides的验证和准备 3、应用初始化前的后处理器。给BeanPostProcessors一个机会来返回代理来替代真正的bean实例 4、bean的常规创建
           5.1.3.4 bean的常规创建：1、清除缓存 2，实例化bean(工厂方法，解析构造函数及构造函数的实例化) 3、MergedBeanDefinitionPostProcessor的应用（Autowire注解通过这个方法实现预解析） 4、创建bean的ObjectFactory，用于处理循环依赖 5、属性填充，初始化bean 6循环依赖的检查 7注册DisposableBean

    5.2原型bean的创建过程：1记录当前bean正在创建  2、bean的常规创建（同单例bean调用的方法是一样的） 3、移除当前bean正在创建的记录