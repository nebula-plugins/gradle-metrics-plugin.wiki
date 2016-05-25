The plugin can persist data against either Elasticsearch, a generic REST endpoint or to a Splunk Indexer/Forwarder. If configured to use Elasticsearch, data is persisted to the `build-metrics-default` and `logstash-build-metrics-default-yyyyMM` indices for `build` and `log` events respectively. For the REST configuration, both types of data are POSTed to the same endpoint, but the payload 
varies based on type:
 
build data: 

```json
{
  "eventName" : "build_metrics",
  "payload" : {
    "buildId": "generated build id",
    "build": "escaped build json"
  }
}
```

logs:

```json
[
  {
    "eventName": "build_logs",
    "payload": {
      "buildId": "generated build id",
      "log": "log data"
    }
  },
  {
    "eventName": "build_logs",
    "payload": {
      "buildId": "generated build id",
      "log": "log data 2"
    }
  }
]
```

If configured to use Splunk, there will be two input types to index the build event:

* Splunk Forwarder
* Splunk indexer HTTP Event Collector

If **FORWARDER** is chosen, the data build event will be persisted in the forwarder configured *index* and *sourcetype*. If **HTTP_COLLECTOR** is chosen the data will be indexed according to the event collector configuration in the Splunk Indexer.
