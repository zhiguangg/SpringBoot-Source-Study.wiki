# SpringBoot Autoconfig principle:
1. when SpringBoot starts, it loads the configuration class, which loads **@EnableAutoConfiguration**
2. **@EnableAutoConfiguration**: 
     import AutoConfigurationImportSelector.class to load component
        selectImports(AnnotationMetadata annotationMetadata)