## 用ReentrantLock实现生产者消费者模式
### what
生产者消费者模式是指生产者和消费者通过一个缓冲区（通常是一个队列）的进行通讯。生产者生产完数据之后不用等待消费者处理，直接放到缓冲区，消费者不找生产者要数据，而是直接从缓冲区里取，这样既能够保持生产者和消费者的并发处理，也可以平衡生产者和消费者的处理能力。
### why
异步调用时间长了，可能会积累很多请求，导致在等待的线程和Socket链接越来越多，最终在超过服务器承受能力的时候导致崩溃
**降低生产者和消费者之间的耦合性**
**生产者和消费者可以并行运行**
**平衡生产者和消费者的处理能力**
### how
```java
@Test
    public void test01() throws InterruptedException {
        ReentrantLock lock = new ReentrantLock();
        Condition full = lock.newCondition();
        Condition empty = lock.newCondition();
        Queue<String> queue = new ConcurrentLinkedQueue<>();
        Thread producer = new Thread(()->{
            int i = 0;
            while(true) {
                lock.lock();
                if(queue.size() == 10){
                    System.out.println("队列满了，生产者休息");
                    try {
                        full.await();
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
                queue.offer("大米" + ++i);
                empty.signal();
                lock.unlock();
                try {
                    if(i % 10 == 0){
                        System.out.println("生产者休息20秒");
                        TimeUnit.SECONDS.sleep(20);
                        System.out.println("生产者开始干活儿");
                    }
                    TimeUnit.MILLISECONDS.sleep(500);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });
        Thread consumer = new Thread(()->{
            int i = 0;
            while(true) {
                lock.lock();
                if(queue.size() == 0){
                    System.out.println("队列空了，休息,等待生产者生产");
                    try {
                        empty.await();
                        System.out.println("生产者开始生产，消费者开始干活");
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
                System.out.println("消费者消费：" + queue.poll() + "消费后队列长度为"+ queue.size());
                full.signal();
                lock.unlock();
                try {
                    TimeUnit.MILLISECONDS.sleep(1500);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });
        producer.start();
        consumer.start();
        TimeUnit.MINUTES.sleep(10);
    }
```