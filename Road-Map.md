### Released:
* Jersey **2.28** - The initial release, contains updated dependencies and new licenses, **January 2019**.
* Jersey **2.29** - Release of fixes provided by the community as well as new features, **June 2019**. The features include:
  * Possibility to pass Configuration properties from the environment variables or a config file
  * Microprofile Rest Client 1.2 support 
  * Update to Jetty connectors - based on feedback in the issue tracker, connectors should allow for richer configuration
  * JDK 11 support
  * Possibility to use HK2 AbstractBinder again
  * Spring 5 module
* Jersey **2.29.1** - Jakarta RESTful Web Services 2.1.6 compliant, **September 2019** The changes include:
  * Microprofile Rest Client 1.3.1 support
  * Update to Apache connectors - allows for richer configuration

***
### Planned: 
* Jersey 2.30 - The next release to appear in December. The planned features include:
  * HeaderDelegateProvider functional (again)
  * HK2 skips @Inject fields (with CDI extension module) unless declared by HK2CustomBoundsTypeProvider
  * Fix the HK2 AbstractBinder not to be invoked twice
  * Update to Jetty, Netty and Apache Connectors
  * add PreInvocationInterceptor and PostInvocationInterceptor SPI
* Jersey 2.31 - The release using the old javax.ws.rs API
  * Automatic module names
  * Configurable Jersey behavior using ExternalConfigurationProvider introduced in 2.29
* Jersey 3.0 Jakarta Restful Web Services 2.2 compliant release. Jakarta REST bootstrap API included. jakarta.ws.rs API supported
  * Module info corresponding to the automatic module names
* Jersey 3.0.1 - Release compatible with Jakarta REST 2.2 but not with Jakarta REST 2.3, yet.
* Jersey 3.0.2 - [Jakarta REST 2.3](https://github.com/eclipse-ee4j/jaxrs-api/wiki/JAX-RS-2.3-Discussion) compliant release.

***

* Jersey 4.0 - [Jakarta REST 3.0](https://github.com/eclipse-ee4j/jaxrs-api/wiki/JAX-RS-3.0-Discussion) compliant release 
