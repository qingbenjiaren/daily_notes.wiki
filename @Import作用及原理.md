## SpringBoot中@Import的作用和原理
### @Import的作用
先看源码注释
```java
/**
 * Indicates one or more <em>component classes</em> to import &mdash; typically
 * {@link Configuration @Configuration} classes.
 *
 * <p>Provides functionality equivalent to the {@code <import/>} element in Spring XML.
 * Allows for importing {@code @Configuration} classes, {@link ImportSelector} and
 * {@link ImportBeanDefinitionRegistrar} implementations, as well as regular component
 * classes (as of 4.2; analogous to {@link AnnotationConfigApplicationContext#register}).
 *
 * <p>{@code @Bean} definitions declared in imported {@code @Configuration} classes should be
 * accessed by using {@link org.springframework.beans.factory.annotation.Autowired @Autowired}
 * injection. Either the bean itself can be autowired, or the configuration class instance
 * declaring the bean can be autowired. The latter approach allows for explicit, IDE-friendly
 * navigation between {@code @Configuration} class methods.
 *
 * <p>May be declared at the class level or as a meta-annotation.
 *
 * <p>If XML or other non-{@code @Configuration} bean definition resources need to be
 * imported, use the {@link ImportResource @ImportResource} annotation instead.
 *
 * @author Chris Beams
 * @author Juergen Hoeller
 * @since 3.0
 * @see Configuration
 * @see ImportSelector
 * @see ImportBeanDefinitionRegistrar
 * @see ImportResource
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Import {

	/**
	 * {@link Configuration @Configuration}, {@link ImportSelector},
	 * {@link ImportBeanDefinitionRegistrar}, or regular component classes to import.
	 */
	Class<?>[] value();

}
```
该注解源码的注释把该类的作用描述得非常清晰：
- 表示要导入的一个或多个组件类，通常是Configuration类
- 提供与Spring XML中的{@code <import />}元素等效的功能。
    - 允许导入Configuration类、ImportSelector实现类、ImportBeanDefinitionRegistrar实现类以及普通的component类
- 可以对bean（@Bean）本身进行自动装配，也可以对声明bean的配置类实例进行自动装配。
- 可以在类级别或作为元注释声明。
### @Import原理
**源码入口**
- ConfigurationClassParser#processConfigurationClass
- ConfigurationClassParser#doProcessConfigurationClass
- ConfigurationClassParser#processImports