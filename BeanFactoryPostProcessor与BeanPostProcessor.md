## 前置知识
Spring先将配置文件进行解析，然后生成相应的BeanDefinition集合，再通过BeanDefinition创建相应的Bean集合
Bean的创建流程分为：
- bean的实例化
- bean的属性填充（**DI**）
- bean的初始化
了解完上面的知识后，再对BeanFactoryPostProcessor和BeanPostFactory进行解释
## BeanFactoryPostProcessor
BeanFactoryPostProcessor的执行是在bean的实例化以前，对BeanDefinition对象进行操作
参考：<context:property-placeholder location="db.properties"/>
- 根据指定位置去加载property配置文件，然后将key/value数据保存起来
- 通过PropertyPlaceholerConfig对象（实现了BeanFactoryPostProcessor）去将所有的BeanDefinition对象进行处理，将BeanDifinition对象中包含$符号的属性值，用第一步获取到的value进行替换
以上就是通过例子对BeanFactoryPostProcessor的作用对象和作用进行的解释
  
## BeanPostProcessor
BeanPostProcessor的执行是在bean的初始化阶段，对bean对象进行后置处理，spring的AOP就是通过BeanPostProcessor实现的

