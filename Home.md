
# Connectors wiki


## Setting up a gemfire client cache

### Sample VCAP_SERVICES

To use this connector it's assumed that you have a gemfire service bound to your app with the following format:

```javascript

{
"p-gemfire":[
{
"name":"gemtest",
"label":"p-gemfire",
"tags":[
"gemfire",
"session_replication"
],
"plan":"PlanNameGoesHere",
"credentials":{
"locators":["192.168.5.85[55221]","192.168.5.86[55221]"],
"username":"cd390983-01db-4dcf-75fd-79289d4fdbcd",
"password":"13917597139205230931"
}
}
]
}

```

### Using CUPS

When using the connector with CUPS, you just need to create a custom user provided service that follows this syntax:

cf cups -p '{"locators":["192.168.5.85[55221]","192.168.5.86[55221]"],"username":"cd390983-01db-4dcf-75fd-79289d4fdbcd",
"password":"13917597139205230931"}'


### Using @ServiceScan

The easiest way to get a ClientCache up and running is by using @ServiceScan annotation. This will setup a client cache with very basic configurations (only the pool of locators). It's an easy way to consume the service for testing purposes. Bellow is a sample example of a spring boot application that creates a client cache

```java

@EnableAutoConfiguration
@Configuration
@ServiceScan
public class Application {
    public static void main(String[] args) {
      SpringApplication.run(Application.class, args);
    }
}

```

### Customizing configuration using ServiceConfig interface

If you need to customize the client cache with options such as PDXSerializer, connection timeouts, you can do so by using a GemfireServiceConnectorConfig instance and providing that to the cloud connector to start the service for you. Assuming you have a service instance named "gemtest" bound to your application in PCF, the following code will configure a PDX serializer for the client cache. This class is modification of the gemfire rest data repositories found at [Accessing Gemfire data with a REST interface](http://spring.io/guides/gs/accessing-gemfire-data-rest/)

```java
@Configuration
@EnableGemfireRepositories
@Import(RepositoryRestMvcConfiguration.class)
@EnableAutoConfiguration
public class Application {
	
	
	@Bean
	/**
	 * The current implementation of Spring Cloud connector does not allow to set a custom config for generic data services, until
	 * https://github.com/spring-cloud/spring-cloud-connectors/issues/102 gets fixed you need to provid the cloud bean on your own
	 * 
	 */
	public Cloud cloud() {
		CloudFactory factory = new CloudFactory();
		return factory.getCloud();
	}
	

	
	@Bean
	/**
	 * This sets up a serviceconfig and then configure the PDX serializer to use reflection on pojo classes. This allows us to use
	 * OQL on the server without having issues with ClassNotFoundException 
	 * 
	 * @param cloud - Cloud bean
	 * @return
	 */
	GemFireCache cache(Cloud cloud){
		GemfireServiceConnectorConfig serviceConnectorConfig = new GemfireServiceConnectorConfig();
		serviceConnectorConfig.setPdxSerializer(new  ReflectionBasedAutoSerializer("hello.Person"));
		serviceConnectorConfig.setPdxPersistent(true);
		return cloud.getServiceConnector("gemtest",ClientCache.class, serviceConnectorConfig);
	}
	
	
	
	@Bean
	/**
	 * Spring Data Gemfire requires a Pool bean for setting up the repositories, we just provide the one that the connector creates and expose
	 * it as a managed bean
	 * 
	 * @param cache
	 * @return
	 */
	public Pool pool(GemFireCache cache){
		return ((ClientCache)cache).getDefaultPool();
	}
	
	@Bean
	/**
	 * Spring repositories will need a region exposed via a bean to work
	 * @param cache
	 * @return
	 */
	public ClientRegionFactoryBean personRegion(GemFireCache cache){
		
		ClientRegionFactoryBean region = new ClientRegionFactoryBean<>();
		region.setCache(cache);
		region.setName("person");
		region.setShortcut(ClientRegionShortcut.PROXY);
		return region;
		
	}	

	
	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
}


```