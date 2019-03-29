Configuration should be done via the `metrics` Gradle extension. 

### Sanitize properties

gradle-metrics-plugin collects Environment and System properties. There are times where sensitive information could be exposed by doing this. To avoid it, you can configure the plugin to sanitize either known keys or by regex. 

#### Sanitize Regex

```
metrics {
     sanitizedPropertiesRegex = "(?i).*\\_(TOKEN|KEY|SECRET|PASSWORD)\$"
}
```

By default, the plugin will apply above's regex to prevent any environment or system property that ends with `_TOKEN`, `_KEY`, `_SECRET`, `_PASSWORD` from being exposed.

#### Sanitize known keys

```
metrics {
     sanitizedProperties = ["MY_TOKEN", "MY_SECRET"]
}
```
 
### Elasticsearch configuration  
 
    metrics {
        dispatcherType = 'ES_HTTP'              // default is the Elasticsearch HTTP client. ES_CLIENT is also available.
        hostname = 'myescluster'                // default is 'localhost'
        httpPort = 59300                        // default is 9200
        indexName = 'myindexname'               // default is 'default'. Builds metrics and log data index names
                                                // are derived from this setting (e.g. `build-metrics-default` and 
                                                // `logstash-build-metrics-default-yyyyMM`)
        rollingIndex = true                     // default is false. If true, appends `-yyyyMM` to build-metrics index.                                         
                  
        esBasicAuthUsername = 'user'            // only for ES_HTTP.  If not set, no authentication will be used.
        esBasicAuthPassword = 'pass'            // this value should be read in from a properties file
        
        metricsIndexMappingFile = 'loc/of/file' // location of the mapping file for creation of rolling metrics indices (optional)
    }

Starting on v8.4.0, it is also possible to configure the full URI for ES. Example:

```
metrics {
    dispatcherType = 'ES_HTTP'              // default is the Elasticsearch HTTP client. ES_CLIENT is also available.
    fullURI = 'http://my-url/mypath:59300'              
    indexName = 'myindexname'               // default is 'default'. Builds metrics and log data index names
                                            // are derived from this setting (e.g. `build-metrics-default` and 
                                            // `logstash-build-metrics-default-yyyyMM`)
    rollingIndex = true                     // default is false. If true, appends `-yyyyMM` to build-metrics index.                                         
              
    esBasicAuthUsername = 'user'            // only for ES_HTTP.  If not set, no authentication will be used.
    esBasicAuthPassword = 'pass'            // this value should be read in from a properties file
    
    metricsIndexMappingFile = 'loc/of/file' // location of the mapping file for creation of rolling metrics indices (optional)
}
```

### REST configuration 
 
    metrics {
        dispatcherType = 'REST'
        restUri = 'https://server.com/rest/endpoint'      // default is 'http://localhost/metrics'
        restBuildEventName = 'my_build_events'            // default is 'build_metrics'
        restLogEventName = 'my_log_events'                // default is 'build_logs'  

        headers['myHeader_key'] = 'header_value'          // optional, default is empty MAP object
    } 

### Splunk configuration 

**IMPORTANT**: to use `gradle-metrics-plugin` with Splunk, it is required to add the self-signed Splunk ssl certificate to the JDK keyStore.

#### Splunk HTTP_COLLETOR

    metrics {
        dispatcherType = 'SPLUNK'

        splunkInputType = 'HTTP_COLLECTOR'                                        // input type to persist the build event
        splunkUri = 'https://mysplunk.com/services/collector'                     // splunk indexer URI for Http Collector
        headers['Authorization'] = 'Splunk 8BA5A780-6B3A-472D-BF2F-CF4E9FFF4E9D'  // Splunk Auth token is mandatory Authorization header for HTTP Collector  
    }

#### Splunk FORWARDER

    metrics {
        dispatcherType = 'SPLUNK'

        splunkInputType = 'FORWARDER'                                                                    // input type to persist the build event
        splunkUri = 'https://mysplunk.com/services/receivers/simple?index=main&sourcetype=gradle_builds' // splunk forwarder URI, here the sourcetype and the index could be defined
        headers['Authorization'] = 'Basic YWRtaW46Y2hhbmdlbWU='                                          // basic auth with user and password base64 is mandatory to request via Splunk Forwarder 
    }
