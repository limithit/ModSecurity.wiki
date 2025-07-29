# Configuration References
```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;
worker_rlimit_nofile   10240;
# Load dynamic modules. See /usr/share/doc/nginx/README.dynamic.
#include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request"'
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for" "$server_name--$request_id"'
                      '"$upstream_addr" "$upstream_response_time" "$request_time" "$http_x_custom_header"';

    access_log  /var/log/nginx/access.log  main;

    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsecurity/modsecurity.conf;
    modsecurity_transaction_id "$server_name--$request_id";
    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    keepalive_timeout   65;
    types_hash_max_size 4096;
    client_max_body_size 100m;
    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;
    server_tokens off;
    proxy_hide_header X-Powered-By;
    proxy_hide_header Server;


    proxy_set_header        Host $host;
    proxy_set_header        X-Real-IP $remote_addr;
    proxy_set_header   REMOTE-HOST $remote_addr;
    proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;

    server_names_hash_bucket_size 128;
    # Load modular configuration files from the /etc/nginx/conf.d directory.
    # See http://nginx.org/en/docs/ngx_core_module.html#include
    # for more information.

    server {
        listen       80;
        listen       [::]:80;
        server_name  _;
       return 444;
    }

     upstream portal_server{
            server 10.1.0.131:80;
            server 10.1.0.132:80;
        }
   server {
          listen       80;
          server_name  node1.xx.com node2.xx.com;
          rewrite ^(.*)$  https://$host$1 permanent;
      }

        server {
        listen 443 ssl;
        server_name node1.xx.com node2.xx.com;
              ssl_certificate       cert/4390688__node.com.pem;
              ssl_certificate_key   cert/4390688__node.com.key;
              ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE:ECDH:AES:HIGH:!NULL:!aNULL:!MD5:!ADH:!RC4;
              ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
              ssl_prefer_server_ciphers on;
              ssl_session_timeout 5m;

          access_log /var/log/nginx/workstation_access.log;
          error_log /var/log/nginx/workstation_error.log;

            location /{
                
             add_header 'Access-Control-Allow-Origin' '$http_origin' always;
    add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS' always;
    add_header 'Access-Control-Allow-Headers' 'Origin, Content-Type, Accept, Authorization' always;
add_header 'Access-Control-Allow-Credentials' 'true' always;

    # 处理预检请求（OPTIONS）
    if ($request_method = OPTIONS ) {
        add_header 'Access-Control-Max-Age' 1728000;
        add_header 'Content-Type' 'text/plain charset=UTF-8';
        add_header 'Content-Length' 0;
        return 204;
    }
                proxy_pass http://portal_server/;
                proxy_http_version 1.1;
        }
           error_page  403 444  /40x.html;
           location = /40x.html {
            add_header Content-Type 'text/html; charset=utf-8';
             # 'return' command will intercept the modsec_audit record that triggers the rule 'H', which can only be viewed in the error log, if you do not 
             # want to be intercepted, you can use 'echo' command instead  with -add-module=echo-nginx-module
             # Or don't use 'return' to return the response body
             return 200 "<!DOCTYPE html><html><head><meta charset=utf-8><body><p><b>Your access was blocked because the URL accessed may pose a security threat to the site.</b><br>status:&ensp;$status<br>remote_addr:&ensp;$remote_addr<br>server_name:&ensp;$server_name<br>date:&ensp;$time_local<br>tracking ID:&ensp;$request_id</p>";
        }

 }

```

# LogRotate 
```
cat /etc/logrotate.d/modsec
/var/log/modsec_audit.log
{
        rotate 31
        daily
        missingok
        compress
        delaycompress
        notifempty
}
```

## HTTP/3 on modsecurity config

#### build
```
root@iZj6c34p81syrhmg5g67joZ:/usr/local/nginx/modsecurity/rules# /usr/local/nginx/sbin/nginx  -V
nginx version: nginx/1.28.0
built by gcc 13.3.0 (Ubuntu 13.3.0-6ubuntu2~24.04) 
built with OpenSSL 3.0.13 30 Jan 2024
TLS SNI support enabled
configure arguments: --prefix=/usr/local/nginx --with-poll_module --with-threads --with-http_ssl_module --with-http_v2_module --with-http_v3_module --with-http_realip_module --with-http_addition_module --with-http_xslt_module --with-http_image_filter_module --with-http_sub_module --with-http_dav_module --with-http_flv_module --with-http_mp4_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_auth_request_module --with-http_random_index_module --with-http_secure_link_module --with-http_secure_link_module --with-http_slice_module --with-http_stub_status_module --with-http_perl_module --with-stream --with-debug --add-module=/root/ModSecurity-nginx
```
#### conf
```nginx
server {
    listen 443 quic reuseport;
    listen 443 ssl;

    add_header Alt-Svc 'h3=":443"; ma=2592000'; # ma=max-age in seconds (optional but good practice)

    ssl_protocols TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_certificate /usr/local/nginx/ssl/xx.com.pem;
    ssl_certificate_key /usr/local/nginx/ssl/xx.com.key;
    ssl_session_timeout 1d; # Longer session timeout for better performance with HTTP/3

    server_name test.xx.com;

    location / {
        root /usr/local/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
}
}
```