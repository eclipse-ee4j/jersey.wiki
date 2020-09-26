### Released 2.x:
* Jersey 2.32 - The release using the old javax.ws.rs API, **September 2020**
  * new ClientBuilderListener SPI that allows for setting properties as a first thing before the Client is created.
  * MP RestClient allows regexps on @Path of REST interfaces
  * Update MP Rest Client support to 1.4.1
  * It is possible to define priority on Features, to guarantee the order of Feature processing
  * Kryo uses setRegistrationRequired(true) by default 
  * Updated support for Helidon 2.0.2 Connector
  * Allows using Apache HttpEntity as an Entity type for the request
  * Feature that allows for Http 100 usage using the new Expect100ContinueFeature using the default HttpUrlConnector
  * Better settings of READ_TIMEOUT and connection pool constraint for NettyConnector
* Jersey 2.31  - The release using the old javax.ws.rs API, **May 2020**
  * JDK 14, JDK 15 support.
  * Connector for [Helidon Web Client](https://medium.com/helidon/helidon-web-client-72e22f5d509a).
  * Tighten Security on JAXB SaxParserFactory.
  * Automatically Disable WADL when JAXB not on the classpath.
  * READ_TIMEOUT settable per request for Jetty & Netty connectors.
  * Apache connectors able to use System properties
  * Improved [documentation](https://eclipse-ee4j.github.io/jersey.github.io/documentation/latest/index.html)
  * Updated dependencies.
* Jersey **2.30.1** - **February 2020**. The main changes include:
  * Fix Jersey with JDK 11 (JDK 8, JDK12, and JDK13) worked fine with 2.29
  * Fix HK2 AbstractBinder injection in Features
  * Netty Connector allows for reusing Netty Channels
  * When multiple Cookies with the same name are used, the one that is not expired is used.
* Jersey **2.30** - **January 2020**. The improvements include:
  * HeaderDelegateProvider functional (again)
  * HK2 skips @Inject fields (with CDI extension module) unless declared by HK2CustomBoundsTypeProvider
  * HK2 AbstractBinder fix not to be invoked twice
  * Update to Jetty, Netty and Apache Connectors
  * added PreInvocationInterceptor and PostInvocationInterceptor SPI
  * added InvocationBuilderListener SPI
  * Jersey works with JDK 13
* Jersey **2.29.1** - Jakarta RESTful Web Services 2.1.6 compliant, **September 2019** The changes include:
  * Microprofile Rest Client 1.3.1 support
  * Update to Apache connectors - allows for richer configuration
* Jersey **2.29** - Release of fixes provided by the community as well as new features, **June 2019**. The features include:
  * Possibility to pass Configuration properties from the environment variables or a config file
  * Microprofile Rest Client 1.2 support 
  * Update to Jetty connectors - based on feedback in the issue tracker, connectors should allow for richer configuration
  * JDK 11 support
  * Possibility to use HK2 AbstractBinder again
  * Spring 5 module
* Jersey **2.28** - The initial release, contains updated dependencies and new licenses, **January 2019**.
***
### Released 3.x:
* Jersey 3.0.0-M6 - Another public milestone release, **June 2020**. Uses APIs based on the _jakarta_ package that are part of the Jakarta EE 9 effort:
  * Bean Validation, CDI, HK2, JAX-B, JSON-B, JSON-P, JPA, JTA, JSP, Servlet,...
* Jersey 3.0.0-{M2, M3, M4, M5} - Not considered public releases, since there are used non-publicly available milestone dependencies.
* Jersey 3.0.0-M1 - The first milestone release, uses the new _jakarta_ package based JAX-RS 3.0.0-M1 API, **April 2020**.
  * Also depends on _jakarta_ annotation 2.0.0-RC1, and _jakarta_ JAX-B 3.0.0-RC2 APIs. All other APIs are still _javax_ package based.
  * JSON support does not work, Jackson, Yasson, and Moxy still depend on the old _javax_ based JAX-RS API
  * Microprofile REST Client support does not work, it depends on _javax_ based JAX-RS API. 
  * Dropped Jackson1 support
***
### Planned: 
* Jersey 2.33
  * Automatic module names
  * Graal VM support
  * Optionally, drop injection for small services
* Jersey 3.0.0-RC1 Jakarta Restful Web Services 3.0.0 compliant release. A mostly stable release, with passing tests, with functionality mostly equal to Jersey 2.x, except for modules using 3rd party code depending on old _javax_ based API, such as Jackson, Spring, or Microprofile REST Client. 
* Jersey 3.0.0 Jakarta Restful Web Services 3.0.0 compliant release. 
  * jakarta.ws.rs API supported
  * Jakarta EE 9 compatible implementation
* Jersey 3.0.1 - Release compatible with Jakarta REST 3.0.0 but not with Jakarta REST 3.1, yet. 
  
* Jersey 3.1.0 - [Jakarta REST 3.1](https://github.com/eclipse-ee4j/jaxrs-api/wiki/JAX-RS-3.1-Discussion) compliant release.
  * Jakarta REST bootstrap API included.
  * Module info corresponding to the automatic module names


***

* Jersey 4.0 - [Jakarta REST 4.0](https://github.com/eclipse-ee4j/jaxrs-api/wiki/JAX-RS-4.0-Discussion) compliant release 
