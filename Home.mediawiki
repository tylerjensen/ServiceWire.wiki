== Welcome to ServiceWire ==

ServiceWire is a very fast and light weight service host and dynamic client library that simplifies the development and use of high performance remote procedure call (RPC) communication between .NET processes over Named Pipes or TCP/IP.

* [[Why_ServiceWire|Why ServiceWire]]
* [[History_of_ServiceWire|History of ServiceWire]]
* Like us on [https://www.facebook.com/servicewire Facebook]

''' Key Features: '''

* Two fast binary protocols: [[Services_Over_TCP|TCP]] and [[Services_Over_Named_Pipes|Named Pipes]]
* The only RPC service library under active development that supports [[ByRef_Parameters_Overview|out and ref parameters]]
* [[Dynamic_Client_Overview|Dynamically generated client proxy in-memory assembly]]
* [[Fast_Serialization_Overview|Very fast serialization]]
* [[Multiple_Interfaces_Overview|Host multiple service interfaces on single endpoint]]
* [[Singleton_Hosting_Overview|Singleton hosting on multiple protocols and endpoints]]
* [[Aspect_Oriented_Interception_Overview|Aspect oriented interceptor with pre-, post- and exception handling cross cutting]]
* Injectable [[Logging_Overview|Logging]] and [[Stats_Overview|Performance Instrumentation]]
* [[Compression_Overview|Optional parameter and return value compression]]

''' Documentation: '''

* [[GettingStarted|Getting Started]]
* [[Reference|Reference Documentation]]
* [[Best_Practices|Best Practices]]

== Quick Start ==
'''Write an interface like this:'''

<syntaxhighlight lang=csharp>
public interface IMyService
{
    Guid GetId(string source, double weight, int quantity, DateTime dt);
    TestResponse Get(Guid id, string label, double weight, out long quantity);
    long TestLong(out long id1, out long id2);
    List<string> GetItems(Guid id);
}
</syntaxhighlight>


'''Write your implementation and then host it this easily:'''

<syntaxhighlight lang=csharp>
var tcphost = new TcpHost(ipEndpoint, logger, stats);
tcphost.AddService<IMyService>(myService);
</syntaxhighlight>


'''Then write your client code to use the service this easily:'''

<syntaxhighlight lang=csharp>
using (var client = new TcpClient<IMyService>(ipEndpoint))
{
    var id = client.GetId("test1", 3.314, 42);
    int q2 = 4;
    var response = client.Get(id, "mirror", 4.123, out q2)
    var list = client.GetItems(id, new int[] { 3, 6, 9 });
}
</syntaxhighlight>


== Key Sites ==
* [//www.nuget.org/packages/ServiceWire ServiceWire NuGet package]
* [https://github.com/duovia/ServiceWire ServiceWire source code]
* [//www.duovia.net Owner of ServiceWire]
* [//www.tsjensen.com/blog Author of ServiceWire]
