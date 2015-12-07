# 功能介绍
DistributedDispatcher是基于Zookeeper开发的分布式任务调度工具，可处理分布式环境下的竞争性任务，也可借助DistributedDispatcher进行分布式环境的任务协调
使用场景
竞争性任务
当有任务需要竞争性执行的时候，可借助DistributedDispatcher在多实例中选举一个MASTER(一般情况下，一台服务器为一个实例，但也可以存在一台服务器启多个DistributedDispatcher实例，这样的作法从某种效果来说，是增加了当前服务器的选举权重)。
### 举例说明：
如某项目或模块里面有定时任务需要在固定时间点执行，而在线上部署的时候一般最少为两台机器，这就会存在同一时间点，两台机器执行相同任务的情况，降低了效率甚至可能带来一些问题。这时候，就需要从中选举一台主机器执行任务，另一台则不执行。
分布式环境的任务协调与分配
对于不希望全部交由一台服务器执行的计算密集型或IO密集型事务，可以通过DistributedDispatcher来进行任务协调与分配
### 举例说明
在某一时间点，服务需要查询所有未成交状态的订单，将这些订单与外部CP进行状态同步。假如有8万数量的这样订单，可通过DistributedDispatcher来了解当前运行的实例数量有多少及当前的实例所处的排序位置。假如有2实例，当前实例index值为1（0为起始值，1代表顺序为第二），这时候业务就可以考虑让第一个实例执行前5万的订单，第二个实例执行剩余的订单
# 示例代码
竞争性任务示例
``
//不同实例只要作用于同类topic
DistributedDispatcher dispatcher = new DistributedDispatcher("myTopic","10.218.145.189:2181,10.218.145.190:2181");
public void test() throws Exception{
  dispatcher.waitMasterPerm();
  doSomeThing();
}
``
采用上述代码，被指定为MASTER的实例会一直拥有权限执行业务代码，其他实例会在调用waitMasterPerm()方法被堵塞。造成的结果是一个机器一直在执行某一竞争性任务，其他机器都被堵塞等待权限，除非MASTER下线(服务重启或其他原因)，其他机器才有可能获取到执行权限，接管任务。
如果竞争性任务想在多台机器被轮流的执行，只要在执行完任务后，释放MASTER权限便可以达到此类效率
`
DistributedDispatcher dispatcher = new DistributedDispatcher("myTopic","10.218.145.189:2181,10.218.145.190:2181");
public void test() throws Exception{
  dispatcher.waitMasterPerm();
  doSomeThing();
  dispatcher.releaseMasterPerm(); //释放权限，如果是多个实例，那MASTER权限已经转交到其他实例上，如果当前只有一个实例，那当前实例还是MASTER
}
分布式环境的任务协调与分配示例
DistributedDispatcher dispatcher = new DistributedDispatcher("myTopic","10.218.145.189:2181,10.218.145.190:2181");
public void test() throws Exception{
  DistributedState state = dispatcher.getState();
  System.out.println(state.getIndex() + " " + state.getTotal());
  doSomeThing();
}
`
需要注意的是，因为某一台服务断开ZK的连接，ZK发现需要一个很短的时间，所以存在当前的状态返回实例数与实际不符（比如某一台机器断开链接的同时，去调用getState方法）。所以用DistributedDispatcher进行任务协调与分配的业务，需要考虑这种极端场景，确保这种状况的出现不会导致业务问题