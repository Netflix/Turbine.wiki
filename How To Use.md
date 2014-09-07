Turbine can be used with any data source that fits the supported JSON format of key/value pairs delivered via Server Sent Events. However, it is specifically intended for aggregating streams output by [Hystrix](https://github.com/Netflix/Hystrix) so that will be used in all examples.

# Steps

## Get a Hystrix server up and running

Use the [Hystrix Getting Started Guide](https://github.com/Netflix/Hystrix/wiki/Getting-Started) in case you don't already have a server running Hystrix. 

Note that when Turbine starts, it requires your Hystrix enabled servers to be up and running. If they aren't it will just try to re-connect to your servers and you will not get any data. 

Once this is done, you need to know what your hystrix server connection url is

Example 
```
http://my-hystrix-enabled-server-hostname:7080/hystrix.stream
```

If you `curl` this url you should see a continuous stream of hystrix data to your console. If you see this, then your hystrix server is ready to integrate with Turbine, CTRL+C and stop the stream. 

--- being updated for 2.x ---