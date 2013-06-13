#Use Archaius
Turbine uses [Archaius](https://github.com/Netflix/archaius) for it's configuration management. Archaius is simple to use and can support multiple sources of configuration including a simple **config.properties** file on your classpath to help you get started quickly. See the [Archaius Getting Started Guide](https://github.com/Netflix/archaius/wiki/Getting-Started) for more details. 

##Turbine cluster configuration
Turbine uses the concept of **clusters** which is just a group of servers that need to be monitored together. Turbine aggregates all metrics from a cluster of servers together, hence when you request the aggregate feed from Turbine, you need to specify the **cluster** query param. 

Think of clusters as the group of all your app servers deployed to an env such as test or prod. Most folks use a single cluster for a single application in each of their environments. Hence for the app **WeatherService**, the clusters tend to be **weather-svc-prod** and **weather-svc-test**. 

When you want metrics for a specific cluster, you can connect to Turbine to get your metrics like so

```
curl "http://{turbine-hostname}:8080/turbine.stream?cluster=weather-svc-prod"
curl "http://{turbine-hostname}:8080/turbine.stream?cluster=weather-svc-test"
curl "http://{turbine-hostname}:8080/turbine.stream?cluster=weather-svc-canary"

and so on..
```
####
Here is how you tell Turbine what clusters are there in the system.
```
turbine.aggregator.clusterConfig=weather-svc-test,weather-svc-prod,weather-svc-canary
```
You can also have multiple clusters for the same app in the same environment, and Turbine will monitor each of your clusters individually. Hence you can have a setup like **weather-svc-prod-shard1** and **weather-svc-prod-shard2**. 

Fetch these cluster metrics like so 

```
curl "http://{turbine-hostname}:8080/turbine.stream?cluster=weather-svc-prod-shard1"
curl "http://{turbine-hostname}:8080/turbine.stream?cluster=weather-svc-prod-shard2"
```

Note that Turbine **will not** aggregate metrics from different clusters together into one group, since cluster is the grouping criteria used here. Hence you cannot get a single feed or even a union of feeds by requesting something like so 

```
curl "http://{turbine-hostname}:8080/turbine.stream?cluster=weather-svc-prod-shard1,weather-svc-prod-shard2"
```

## Host Connection URL config
Turbine needs to know how to connect to your servers. You do this using a connection url config property. You can have a global property that applies to all clusters, and you can also have a property for each cluster. The cluster specific property takes precedence over the global property. If it is absent, Turbine will just default to the global property. Examples.

#### Global Config
```
turbine.instanceUrlSuffix=:80/my.custom.stream
```
#### Config only for canary cluster
```
turbine.instanceUrlSuffix.weather-svc-prod=:80/my.custom.canary.stream
```
Note that these connection paths must be supported by your servers, else Turbine will not be able to connect to them. 
Also note the colon and the port no included in the config. Turbine connects to your servers like so ...
<code>
    String url =  "http://"  + hostname + urlConfigProperty.get();
</code>
Hence if your connection url to your host was 
```
http://{weather-svc-hostname}:7080/weatherService/hystrix.stream
``` 
Then your url connection config should be 
```
turbine.instanceUrlSuffix=:7080/weatherService/hystrix.stream
```

## InstanceDiscovery config

### ConfigPropertyBasedDiscovery
By default Turbine looks for **turbine.ConfigPropertyBasedDiscovery.default.instances** to be set to the comma separated list of host names. 

Hence, use this for the default cluster
```
turbine.ConfigPropertyBasedDiscovery.default.instances=[ comma separated list ]
```

If you have your own clusters defined using the **turbine.aggregator.clusterConfig** property, then you need to tell Turbine what hosts map to what cluster like so.
```
turbine.ConfigPropertyBasedDiscovery.[ clusterName ].instances= [list of instances]
```

e.g 
```
turbine.ConfigPropertyBasedDiscovery.prod.instances = [list of prod instances]
turbine.ConfigPropertyBasedDiscovery.canary.instances = [list of canary instances]
turbine.ConfigPropertyBasedDiscovery.test.instances = [list of test instances]
```

### FileBasedInstanceDiscovery config

Turbine provides a utility for providing your host names using a file as well. 
First tell Turbine where to find the file 
```
turbine.FileBasedInstanceDiscovery.filePath= [your file path]
```
and then tell Turbine to load the FileBasedInstanceDiscovery implementation
```
InstanceDiscovery.impl=com.netflix.turbine.discovery.FileBasedInstanceDiscovery.class
``` 