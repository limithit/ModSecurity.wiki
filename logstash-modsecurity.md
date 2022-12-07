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
    elasticsearch {
      hosts => "192.168.1.2:9200"
      index => "modsecurity-%{+YYYY.MM.dd}"
    }
}

```
