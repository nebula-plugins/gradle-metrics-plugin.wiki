In some scenarios you might want to include additional metrics in your build reports. This is supported though 
integration with the [nebula.info-broker](https://github.com/nebula-plugins/gradle-info-plugin#info-broker-plugin-broker) 
plugin, which acts as a bridging point between plugins that wish to generate custom metrics and `gradle-build-metrics`. 

To use, write a plugin that depends on [nebula.info-broker](https://github.com/nebula-plugins/gradle-info-plugin#info-broker-plugin-broker)
and use code similar to this:

```groovy
project.plugins.withType(InfoBrokerPlugin) { 
    it.addReport('myCustomReport', 'some value or object')
}
``` 

Every report will appear as a top-level element in the data model. 
