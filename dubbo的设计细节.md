### Version
服务提供者在发布服务时，可以提供默认版本号，架构师在设计架构时应该考虑这点，方便后面的灰度升级，就是说，服务提供者业务逻辑有改变时，可以面向接口设计一个新的实现类，然后以不同的版本号发布到zk，对于服务提供者，就算不变更dubbo接口的version,也不会影响以前的逻辑
  
**provider.xml**
```xml
<dubbo:application name="xxxxx-provider-version"/>
<dubbo:registry address="zookeeper://192.168.1.200:2181"/>
<bean id="oldService" ...../>
<bean id="newService" ...../>
<dubbo:service interface="com.melo.SomeService" ref = "oldService" version="0.0.1"/><dubbo:service interface="com.melo.SomeService" ref = "newService" version="0.0.2"/>
```
  
**consumer.xml**
```xml
<dubbo:application name="xxxxx-comsumer-version"/>
<dubbo:registry address="zookeeper://192.168.1.200:2181"/>
<!--指定消费0.0.1版本 -->
<dubbo:reference id="someService" version="0.0.1" interface="com.melo.SomeService"/>
<dubbo:reference id="someService" version="0.0.2" interface="com.melo.SomeService"/>
```