## 简介
SimCivil使用RPC（Remote Procedure Call）处理服务端和客户端以及（将来）分布式服务间的通信。由于目前`.net core`平台上没有很好的RPC框架，因此造轮子自己实现一个。

`SimCivil.Rpc`使用[Azure/DotNetty](https://github.com/Azure/DotNetty)作为底层网络框架，利用[castle.DynamicProxy](https://github.com/castleproject/Core) 动态生成代理对象，以IoC（[Autofac](https://github.com/autofac/Autofac)）的方式管理远程服务。
## 参考用法
### 服务端
首先对于要实现的服务，需要有一个接口使得服务端和客户端能够对应
```csharp
    public interface ITestServiceA
    {
        string GetName();
        string HelloWorld(string name);
        int NotImplementedFuc(int i);
        string GetSession(string key);
    }
```
目前只支持不带有泛型、~~~异步~~~、委托等特性的普通方法，不支持属性、事件、回调、字段等成员。可以支持带有Task返回的异步方法。

然后再根据接口实现服务端的具体执行类
```csharp
    public class TestServiceA : ITestServiceA
    {
        public IRpcSession Session { get; }
        public string Name { get; set; }

        public TestServiceA(IRpcSession session)
        {
            Session = session;
        }

        public string GetName()
        {
            return Name;
        }

        public string HelloWorld(string name)
        {
            Name = name;

            return $"Hello {name}!";
        }

        public int NotImplementedFuc(int i)
        {
            throw new NotImplementedException();
        }

        public string GetSession(string key)
        {
            return Session[key].ToString();
        }
    }
```
其中`IRpcSession`包含了当前会话的持久化信息，可以在不同服务间共享（目前只有`LocalRpcSession`只能在单个服务端内共享）。`IRpcSession`可以在构造函数通过注入获取，当客户端断开服务群时销毁。

注意服务中所有触发的异常都可以被自动转发到客户端，之后会设计一种机制选择性的返回异常信息。

随后配置Rpc服务端容器，设定要暴露的服务
```csharp
var builder = new ContainerBuilder();
builder.UseRpcSession();
builder.RegisterRpcProvider<TestServiceA, ITestServiceA>().InstancePerChannel();

var server = new RpcServer(builder.Build());
server.Bind(9999).Run().Wait();
```
`builder.UseRpcSession()`启用会话功能。除了通过调用`builder.RegisterRpcProvider<TestServiceA, ITestServiceA>()`在构造容器时暴露服务，还可以在继承正常注册容器服务后调用`server.Expose<ITestServiceA>()`实现。 

~~~一般情况下都要配置`InstancePerChannel`来让每个客户端对应一个服务的实例。否则没法正常使用会话功能，之后会想一个更好的办法来让所有客户端共享一个服务的实例。~~~ 除了使用`InstancePerChannel`来让每个客户端对应一个服务的实例。还可以使用`SingleInstance`单例模式，此时通过注册`ISessionRequred`后使用`ISessionRequred。Session`获取当前线程对应的会话（若服务内有多线程代码需自行处理）。
### 客户端
客户端也需要服务的接口`ITestServiceA`。
```csharp
using (RpcClient client = new RpcClient())
{
     client.Bind(9999).ConnectAsync().Wait();

     var name = "test";

     var service = client.Import<ITestServiceA>();

     Assert.Equal(service.HelloWorld(name), $"Hello {name}!");
     Assert.Equal(service.GetName(), name);
}
```
配置方法与服务端相似，随后通过`Import`方法获取代理类。接下来的用法就与调用本地方法一样了。