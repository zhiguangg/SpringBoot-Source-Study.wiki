# SpringBoot Autoconfig principle:
1. when SpringBoot starts, it loads the configuration class, which loads **@EnableAutoConfiguration**
2. **@EnableAutoConfiguration**: 
     * import AutoConfigurationImportSelector.class to load components
        * selectImports(AnnotationMetadata annotationMetadata)
            * AutoConfigurationMetadata autoConfigurationMetadata = AutoConfigurationMetadataLoader
				.loadMetadata(this.beanClassLoader);
            * AutoConfigurationEntry autoConfigurationEntry = getAutoConfigurationEntry(autoConfigurationMetadata,
				annotationMetadata);
               * List<String> configurations = getCandidateConfigurations(annotationMetadata, attributes);
                 * List<String> configurations = SpringFactoriesLoader.loadFactoryNames(getSpringFactoriesLoaderFactoryClass(),
				getBeanClassLoader());
                   * List<String> factoryNames = loadFactoryNames(factoryClass, classLoaderToUse);
                     * String factoryClassName = factoryClass.getName();

		             * return loadSpringFactories(classLoader).getOrDefault(factoryClassName, Collections.emptyList());
                      *Enumeration<URL> urls = (classLoader != null ?
					classLoader.getResources(FACTORIES_RESOURCE_LOCATION) :
					ClassLoader.getSystemResources(FACTORIES_RESOURCE_LOCATION));
                      *public static final String FACTORIES_RESOURCE_LOCATION = "META-INF/spring.factories";
                        iterate through META-INT/spring.factories, convert to properties
### In summary, add all xxxAutoConfiguration in EnableAutoConfigurations from classpath META-INF/spring.factories into IOC container and use them to do auto configuration

### Spring Boot AUTO-CONFIGURATION REPORT: 
* @EnableAutoConfigurations have lots of xxxAutoConfiguration, will not take effect unless @ConditionalOnxxx is true. 

* How to know which AutoConfiguration is taking effect?
debug=true, console will generate AUTO-CONFIGURATION REPORT: Positive matches and Negative matches, then can look into specific properties.
