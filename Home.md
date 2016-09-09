# **dotnet core remote service invocation project**

dotnetcorersi is a TCP based solution for remote service invocation in dotnet core framework 

### Host your service
            // Initialize new instance of RemoteServiceContainer
            var container = new RemoteServiceContainer();

            // Register MyCustomService as IMyCustomService 
            container.RegisterService(typeof(IMyCustomService), new MyCustomService());

            // Open connection 
            container.Open(serverIp, port);

### Initialize service proxy in client side
            // Create instance of ServiceChannel
            var servicesChannel = new ServiceChannel(serverIp, port);

            // Generate remote service proxy
            var proxy = servicesChannel.GetRemoteService<IMyCustomService>();

### Use your service
            // Do some work in the server context
            proxy.DoSomething();

## Supported features:
* Multiple services hosting under the same container
* Multiple requests handlers
* Service method overload
* Custom JSON serializeable objects
* dotnet JSON serializable objects
* Exception handling

## Examples
### Open connection on MAC OS machine:
![](https://github.com/imatitya/netcorersi/blob/master/pics/iMac.png)

**Hosting the following contract:**

    public interface IMyCustomService
    {
        void DoSomething();

        int Sum(int x, int y);

        long Sum(long x, long y);

        string GetMachineName();

        User GetAuthor();

        string EmbeddedJObject();

        void ThrowAnException();
    }

### Consume services from windows machine:
**Get remote machine hostname**

![](https://github.com/imatitya/netcorersi/blob/master/pics/machinename.PNG)

**Custom object as service return value**

![](https://github.com/imatitya/netcorersi/blob/master/pics/author.PNG)

**String representation of JObject as service return value**

![](https://github.com/imatitya/netcorersi/blob/master/pics/json.PNG)

**Use method overload**

![](https://github.com/imatitya/netcorersi/blob/master/pics/methodoverload.PNG)

**Get the error message in case of exception**

![](https://github.com/imatitya/netcorersi/blob/master/pics/exception.PNG)

## Project dependencies
* http://www.newtonsoft.com/json - Serialize objects to byte[] and vice versa
* http://www.castleproject.org/ - Generate proxies

Please be advised that dotnet core version of the castle project is not yet available in Nuget manager so you will have to download the sources from the project website. 
