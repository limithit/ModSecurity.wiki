Welcome to the ModSecurity wiki!
# INSTALL modsecurity
https://github.com/SpiderLabs/ModSecurity/wiki/Compilation-recipes-for-v3.x

https://github.com/SpiderLabs/ModSecurity

https://github.com/coreruleset/coreruleset

https://github.com/maxmind/libmaxminddb/releases/tag/1.6.0

```
mkdir -p  /etc/nginx/modsecurity
cp coreruleset/crs-setup.conf.example /etc/nginx/modsecurity/crs-setup.conf
cp -r coreruleset/rules/ /etc/nginx/modsecurity
cp ModSecurity/unicode.mapping  /etc/nginx/modsecurity/
cp ModSecurity/modsecurity.conf-recommended /etc/nginx/modsecurity/modsecurity.conf
cd /etc/nginx/modsecurity/rules/ && mv REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf.example \
  && mv RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf.example  RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf


```
# Configuration
less /etc/nginx/modsecurity/rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf
```
 SecRuleRemoveById 200002 200007
 SecRule REQUEST_URI "@beginsWith /oapi/record/start/edit" "id:1001,phase:1,pass,nolog,ctl:ruleRemoveById=931100"
 SecRule REQUEST_URI "@beginsWith /oapi/record/start/edit" "id:1002,phase:1,pass,nolog,ctl:ruleRemoveById=949110"
 SecRule REQUEST_URI "@beginsWith /oapi/record/handle/list" "id:1003,phase:1,pass,nolog,ctl:ruleRemoveById=920170"
```
```
alias melidmsg='grep -o "\[id [^]]*\].*\[msg [^]]*\]" | sed -e "s/\].*\[/] [/" \
-e "s/\[msg //" | cut -d\  -f2- | tr -d "\]\"" | sed -e "s/(Total .*/(Total ...) .../" \
-e "s/Incoming and Outgoing Score: [0-9]* [0-9]*/Incoming and Outgoing Score: .../"'

cat /var/log/modsec_audit.log |melidmsg |sort|uniq -c|sort -rn
```

```nginx
.............
http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsecurity/modsecurity.conf;
...........
```

less /etc/nginx/modsecurity/modsecurity.conf
```q
........
#SecRuleEngine DetectionOnly
SecRuleEngine On
Include /etc/nginx/modsecurity/crs-setup.conf
Include /etc/nginx/modsecurity/rules/*.conf
........
```

## integration fail2ban

Very simple, create /etc/fail2ban/filter.d/nginx-modsecurity.conf with:
```
# modsecurity v3.0.7
# Fail2Ban nginx-modsec filter

[INCLUDES]

before = common.conf

[Definition]

#match 4xx or 5xx
failregex = (?: \[client <HOST>\]) ModSecurity:\s+(?:\[(?:\w+ \"[^\"]*\"|[^\]]*)\]\s*)*Access denied with code [45]\d\d

#only match 403
#failregex = (?: \[client <HOST>\]) ModSecurity:\s+(?:\[(?:\w+ \"[^\"]*\"|[^\]]*)\]\s*)*Access denied with code 403

ignoreregex = 
```
And add a section within /etc/fail2ban/jail.conf with:
```
[nginx-modsecurity]
enabled = true
port = http,https
filter = nginx-modsecurity
logpath = /var/log/nginx/*error.log
maxretry = 3
logencoding = utf-8
bantime = 72h
findtime = 1h
```

So in /var/log/fail2ban.log, any time the same IP triggers modsecurity 6 times in 1 hours  (fail2ban findtime=72h) you should see:
```
2022-09-05 13:49:41,956 fail2ban.filter         [10360]: INFO    Added logfile: '/var/log/nginx/logs/error.log' (pos = 75639, hash = f1e0404f6d1a5af57d9a39ba9c8dc93188
2022-09-05 13:49:41,957 fail2ban.filter         [10360]: INFO      encoding: UTF-8
2022-09-05 13:49:41,958 fail2ban.filter         [10360]: INFO      maxRetry: 2
2022-09-05 13:49:41,958 fail2ban.filter         [10360]: INFO      findtime: 3600
2022-09-05 13:49:41,958 fail2ban.actions        [10360]: INFO      banTime: 259200
2022-09-05 13:49:41,961 fail2ban.jail           [10360]: INFO    Jail 'nginx-modsecurity' started
2022-09-05 13:50:03,238 fail2ban.filter         [10360]: INFO    [nginx-modsecurity] Found 192.168.181.1 - 2022-09-05 13:49:25
2022-09-05 13:50:03,238 fail2ban.filter         [10360]: INFO    [nginx-modsecurity] Found 192.168.181.1 - 2022-09-05 13:49:25
2022-09-05 13:50:03,239 fail2ban.filter         [10360]: INFO    [nginx-modsecurity] Found 192.168.181.1 - 2022-09-05 13:49:26
2022-09-05 13:50:03,239 fail2ban.filter         [10360]: INFO    [nginx-modsecurity] Found 192.168.181.1 - 2022-09-05 13:49:48
2022-09-05 13:50:04,009 fail2ban.actions        [10360]: NOTICE  [nginx-modsecurity] Ban 192.168.181.1
```
