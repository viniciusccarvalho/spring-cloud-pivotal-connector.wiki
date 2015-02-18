
# Connectors wiki


## Setting up a gemfire client cache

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