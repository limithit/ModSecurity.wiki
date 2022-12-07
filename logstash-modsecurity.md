```
edit/etc/nginx/modsecurity/modsecurity.conf
SecAuditLogFormat JSON
```

less /etc/logstash/conf.d/modsecurity.conf
```
input {
  file { 
    path => ["/var/log/modsec_audit.log"]
    codec =>   json 
  }

}


output {
  if [event_type] and [event_type] != 'stats' {
    elasticsearch {
      hosts => "192.168.1.2:9200"
      index => "modsecurity-%{event_type}-%{+YYYY.MM.dd}"
      template_overwrite => true
      template => "/etc/logstash/elasticsearch7-template.json"
    }
  } else {
    elasticsearch {
      hosts => "192.168.1.2:9200"
      index => "modsecurity-%{+YYYY.MM.dd}"
      template_overwrite => true
      template => "/etc/logstash/elasticsearch7-template.json"
    }
  }
}
```
cat elasticsearch7-template.json
```
{
  "template" : "logstash-*",
  "version" : 60001,
  "settings" : {
    "number_of_replicas": 0,
    "index.refresh_interval" : "5s"
  },
  "mappings" : {
    "dynamic_templates" : [ {
      "message_field" : {
        "path_match" : "message",
        "match_mapping_type" : "string",
        "mapping" : {
          "type" : "text",
          "norms" : false
        }
      }
    }, {
      "string_fields" : {
        "match" : "*",
        "match_mapping_type" : "string",
        "mapping" : {
          "type" : "text", "norms" : false,
          "fields" : {
            "keyword" : { "type": "keyword", "ignore_above": 256 }
          }
        }
      }
    } ],
    "properties" : {
      "@timestamp": { "type": "date"},
      "@version": { "type": "keyword"},
      "geoip"  : {
        "dynamic": true,
        "properties" : {
          "ip": { "type": "ip" },
          "location" : { "type" : "geo_point" },
          "latitude" : { "type" : "half_float" },
          "longitude" : { "type" : "half_float" }
        }
      }
    }
  }
}

```