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

### protocol
**dubbo为什么不适合传输大文件**
为什么不能传大包?
因 dubbo 协议采用单一长连接，如果每次请求的数据包大小为 500KByte，假设网络为千兆网卡(1024Mbit=128MByte) [3:1]，每条连接最大 7MByte(不同的环境可能不一样，供参考)，单个服务提供者的 TPS(每秒处理事务数)最大为：128MByte / 500KByte = 262。单个消费者调用单个服务提供者的 TPS(每秒处理事务数)最大为：7MByte / 500KByte = 14。如果能接受，可以考虑使用，否则网络将成为瓶颈。