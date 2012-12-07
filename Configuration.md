#Use Archaius
Turbine uses [Archaius](https://github.com/Netflix/archaius) for it's configuration management. Archaius is simple to use and can support multiple sources of configuration including a simple **config.properties** file on your classpath to help you get started quickly. See the [Archaius Getting Started Guide](https://github.com/Netflix/archaius/wiki/Getting-Started) for more details. 

##Turbine cluster configuration
Turbine uses the concept of **clusters** which is just a group of servers that need to be monitored together. Turbine aggregates all metrics from a cluster of servers together, hence when you request the aggregate feed from Turbine, you need to specify the **cluster** query param. 

Turbine can be used to monitor multiple clusters, and if you do not specify any, then it just groups all servers into the **default** cluster.  Here is some sample configuration 

```
turbine.aggregator.clusterConfig=test,canary,prod
```

Using this, you can connect to Turbine to get your metrics like so

```
curl "http://localhost:8080/turbine.stream?cluster=test"
curl "http://localhost:8080/turbine.stream?cluster=canary"
curl "http://localhost:8080/turbine.stream?cluster=prod"
```

## Host Connection URL config
Turbine needs to know how to connect to your servers. You can have cluster specific connection config which take precedence over global config. Examples.

#### Global Config
```
turbine.instanceUrlSuffix=:80/my.custom.stream
```

#### Config only for canary cluster
```
turbine.instanceUrlSuffix.canary=:80/my.custom.canary.stream
```

Note that these connection paths must be supported by your servers, else Turbine will not be able to connect to them. 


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
