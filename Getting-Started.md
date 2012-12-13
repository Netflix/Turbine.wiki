Turbine is setup to work directly with [Hystrix](https://github.com/Netflix/Hystrix). It can be used independently as well but requires a different setup. If you are using Turbine outside the context of Hystrix, then refer to the section for setting up your own Turbine enabled server, after which you can skip the first step and follow the rest of the procedure as is.

# Steps

## Get a Hystrix server up and running
Use the [Hystrix Getting Started Guide](https://github.com/Netflix/Hystrix/wiki/Getting-Started) in case you don't already have a server running Hystrix. 

Note that when Turbine starts, it requires your Turbine enabled servers to be up and running. If they aren't it will just try to re-connect to your servers and you will not get any data. 

## Get Turbine installed

### Get the binaries
Turbine ships as a library (jar) and a web-app (war) as well. You can directly fetch the artifacts from [Maven Central Repo](http://search.maven.org/). 

### Want to use Turbine's web-app directly? 
In case you don't have your own web-app, then you can just pull in turbine's war from [Maven](http://search.maven.org/) and run it within a [Tomcat](http://tomcat.apache.org/) container installation. 
Once you do this, skip directly to the next step **Configure Turbine***

### Using your own web-app? 
If you have your own web-app, then follow this procedure once you have pulled in the turbine-core jar and all it's dependencies.  

#### web.xml
Update your web.xml to include the Turbine servlet that it ships with. This is the endpoint to connect to for getting the aggregate stream.

```
  <servlet>
    <description></description>
    <display-name>TurbineStreamServlet</display-name>
    <servlet-name>TurbineStreamServlet</servlet-name>
    <servlet-class>com.netflix.turbine.streaming.servlet.TurbineStreamServlet</servlet-class>
  </servlet>
  
  <servlet-mapping>
    <servlet-name>TurbineStreamServlet</servlet-name>
    <url-pattern>/turbine.stream</url-pattern>
  </servlet-mapping>
```

#### Init Turbine
You need to init the Turbine Aggregator to start monitoring your servers. Note that your servers must be up and running for you to do this. Inject this code into the class that is called when your server starts. 
```
TurbineInit.init();
```

## Configure Turbine
Once your Turbine server is ready to go, you will need to tell Turbine what servers to monitor and how. By default Turbine can read the server list from config. Turbine uses [Archaius](https://github.com/Netflix/Archaius) for it's configuration mechanism. You can use their [Getting Started Guide](https://github.com/Netflix/archaius/wiki/Getting-Started), but early integration is really simple if you are not using them already. By default Archaius looks for a file called **config.properties** on the classpath. Just add this file to the classpath and edit it's contents to be like so

```
turbine.ConfigPropertyBasedDiscovery.default.instances=< comma separated list of your hostnames or just 'localhost'>
```

Next tell Turbine what url to use when it connects to your server. This is the endpoint exposed on your server for the Hystrix metrics. Assuming that the path is ***hystrix.stream***, then add the config property to your ***config.properties*** file. 

```
turbine.instanceUrlSuffix=:8080/hystrix.stream
```

Note that you just need to provide the suffix here. Hence if you connection path were to be  http://<hostname>***:myPort/myConnectionUri***

Then your property needs to be set to ***:myPort/myConnectionUri***

## Start Turbine
Now start your webapp and you should see some helpful logging from Turbine similar to this ...

```
2012-12-05 14:45:20 INFO  com.netflix.turbine.discovery.InstanceObservable$1:260 [InstanceObservable$1] [run]: Rertieved hosts from InstanceDiscovery: 0
2012-12-05 14:45:20 INFO  com.netflix.turbine.discovery.InstanceObservable$1:272 [InstanceObservable$1] [run]: Found hosts that have been previously terminated: 0
2012-12-05 14:45:20 INFO  com.netflix.turbine.discovery.InstanceObservable$1:289 [InstanceObservable$1] [run]: Hosts up:1, hosts down: 0
Dec 5, 2012 2:45:20 PM org.apache.coyote.http11.Http11Protocol start
INFO: Starting Coyote HTTP/1.1 on http-8080
Dec 5, 2012 2:45:20 PM org.apache.coyote.http11.Http11Protocol start
INFO: Starting Coyote HTTP/1.1 on http-8443
Dec 5, 2012 2:45:20 PM org.apache.jk.common.ChannelSocket init
INFO: JK: ajp13 listening on /0.0.0.0:8009
Dec 5, 2012 2:45:20 PM org.apache.jk.server.JkMain start
INFO: Jk running ID=0 time=0/22  config=null
Dec 5, 2012 2:45:20 PM org.apache.catalina.startup.Catalina start
INFO: Server startup in 874 ms
```

You will be able to see **InstanceObservable** discovering your instances and then Turbine will init a connection to your hosts. 

## Connect to Turbine
Now connect with Turbine and you should see the aggregate output similar to what is shown below. 

```
curl "http://localhost:8080/turbine.stream?cluster=default" 
```

Sample output
```
:ping

:ping 

data: {"threadActiveCount":5,"queueSize":25,"totalTaskCount":717919087, "completedTaskCount":717919056,
"type":"DependencyCommandThreadPool","reportingHosts":521,"currentTime":4600489157131,
"maxActiveThreadsInRollingCounter":1125,"largestPoolSize":5190,"rollingThreadExecutions":209774,
"name":"DTS","threadExecutions":717917140}

data: {"threadActiveCount":5,"queueSize":25,"totalTaskCount":717919087, "completedTaskCount":717919056,
"type":"DependencyCommandThreadPool","reportingHosts":521,"currentTime":4600489157131,
"maxActiveThreadsInRollingCounter":1125,"largestPoolSize":5190,"rollingThreadExecutions":209774,
"name":"DTS","threadExecutions":717917140}

data: {"threadActiveCount":5,"queueSize":25,"totalTaskCount":717919087, "completedTaskCount":717919056,
"type":"DependencyCommandThreadPool","reportingHosts":521,"currentTime":4600489157131,
"maxActiveThreadsInRollingCounter":1125,"largestPoolSize":5190,"rollingThreadExecutions":209774,
"name":"DTS","threadExecutions":717917140}
```