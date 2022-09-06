## README
# WordPress ModSecurity Rule Set (WPRS)
This ruleset extends the OWASP CRS (https://github.com/SpiderLabs/owasp-modsecurity-crs) and includes specific rules in order to protect the most critical aspects of the famous WordPress CMS.

## Table of contents
- [Install](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#install)
  - [Use with OWASP CRS](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#use-with-owasp-crs)
- [Configuration](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#configurations)
  - [Real Client IP Address](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#real-client-ip-address)
  - [Mitigate Brute-force](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#mitigate-brute-force-attacks)
    - [Time Span](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#time-span)
    - [Threshold](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#threshold)
    - [Ban period](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#ban-period)
  - [Block user enumeration](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#user-enumeration)
  - [Block access to xmlrpc.php](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#block-access-to-xmlrpcphp)
  - [Log login and logout events](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#log-login-and-logout-events)
- [Test Brute-Froce Attacks](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#test-brute-force-attack)
- [Contribute!](https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset#contribute)


# Install
just clone this repository with `git clone https://github.com/theMiddleBlue/wordpress-modsecurity-ruleset.git`

### Use with OWASP CRS
This rule set is intended to be used with the OWASP CRS3. You just need to clone this repository and then includes it in your modsecurity.conf:

```perl
...

Include wordpress-modsecurity-ruleset/*.conf
```

Optionally you can change the default behavior as described in the 01_SETUP.conf file:

```perl
...

SecAction "phase:1,id:22000000,nolog,pass,t:none,setvar:tx.wprs_client_ip=%{REMOTE_ADDR}"
SecAction "id:22000004,phase:1,nolog,pass,t:none,setvar:tx.wprs_check_bruteforce=1"
SecAction "id:22000005,phase:1,nolog,pass,t:none,setvar:tx.wprs_bruteforce_timespan=120"
SecAction "id:22000010,phase:1,nolog,pass,t:none,setvar:tx.wprs_bruteforce_threshold=5"
SecAction "id:22000015,phase:1,nolog,pass,t:none,setvar:tx.wprs_bruteforce_banperiod=300"
SecAction "id:22000020,phase:1,nolog,pass,t:none,setvar:tx.wprs_log_authentications=1"
SecAction "id:22000025,phase:1,nolog,pass,t:none,setvar:tx.wprs_allow_xmlrpc=0"
SecAction "id:22000030,phase:1,nolog,pass,t:none,setvar:tx.wprs_allow_user_enumeration=0"

Include wordpress-modsecurity-ruleset/*.conf
```

# Configurations

### Real Client IP Address
**Rule 22000000: Client IP Address.** This rule set the "real" client IP Address.
This usually is `%{REMOTE_ADDR}` but when you are behind CloudFlare or a Load Balancer,
the user's IP Address is inside a header parameter like X-Forwarded-For, or True-Client-IP,
or CF-Connecting-IP for CloudFlare. See the `01-SETUP.conf` file for more information:

```perl
SecAction "phase:1,id:22000000,nolog,pass,t:none,setvar:tx.wprs_client_ip=%{REMOTE_ADDR}"
```

### Mitigate Brute-Force Attacks
**Rule 22000004: Enable / Disable Brute-force mitigation.**
When `wprs_check_bruteforce` is set to `1` WPRS will try to mitigate brute-force attacks.
By default it will check if a user performs more then 5 login attempts, in a time span of 2 minutes,
and blocks it for 5 minutes.

```
setvar:tx.wprs_check_bruteforce=1  =  brute-force mitigation enabled
setvar:tx.wprs_check_bruteforce=0  =  brute-force mitigation disabled
```

default: 1

```perl
SecAction "id:22000004,phase:1,nolog,pass,t:none,setvar:tx.wprs_check_bruteforce=1"
```

### Time Span
**Rule 22000005: Time Span.**
How many seconds the login counter will be incremented
on each login attempt on /wp-login.php. For example, if you
want to increment the login attempt counter for a 10 minutes span:

```
setvar:tx.wprs_bruteforce_timespan=600
```

default: 120 (2 minutes)

```perl
SecAction "id:22000005,phase:1,nolog,pass,t:none,setvar:tx.wprs_bruteforce_timespan=120"
```

### Threshold
**Rule 22000010: Threshold.**
This rule set how many login attempts (inside the time span period) WPRS will accepts before ban.
For example, if you set this to 10, WPRS will ban the user at the 11th attempt.

```
setvar:tx.wprs_bruteforce_threshold=10
```

default: 5

```perl
SecAction "id:22000010,phase:1,nolog,pass,t:none,setvar:tx.wprs_bruteforce_threshold=5"
```

### Ban period
**Rule 22000015: Ban period.**
This rule set for how long a user will be banned if a brute-force attempt is detected.
For example, if you want to block a user for 5 mins you'll set this to 300:

```
setvar:tx.wprs_bruteforce_banperiod=300
```

default: 300

```perl
SecAction "id:22000015,phase:1,nolog,pass,t:none,setvar:tx.wprs_bruteforce_banperiod=300"
```

### User enumeration
**Rule 22000030: User Enumeration.**
This rule enable or disable requests like "/?author=1".
An attacker could enumerate all active users by incrementing
the author parameter.

```
setvar:tx.wprs_allow_user_enumeration=1 = allows request like /?author=1
setvar:tx.wprs_allow_user_enumeration=0 = blocks request like /?author=1
```

default: 1

```perl
SecAction "id:22000030,phase:1,nolog,pass,t:none,setvar:tx.wprs_allow_user_enumeration=1"
```

### Block access to xmlrpc.php
**Rule 22000025: XMLRPC.**
This rule enable or disable access on xmlrpc.php script.
Usually many users doesn't use the xmlrpc.php but they leave it
active, and this could lead to a brute-force amplification attacks.

```
setvar:tx.wprs_allow_xmlrpc=1 = allows reuests to xmlrpc.php
setvar:tx.wprs_allow_xmlrpc=0 = blocks reuests to xmlrpc.php
```

default: 1

```perl
SecAction "id:22000025,phase:1,nolog,pass,t:none,setvar:tx.wprs_allow_xmlrpc=1"
```

### Log login and logout events
**Rule 22000020: Log authentication events.**
This rule enable or disable the logging of authentication events.
If you enable this, each time a user login on /wp-login.php a log is produced.

```
setvar:tx.wprs_log_authentications=1 = enables logging
setvar:tx.wprs_log_authentications=0 = disables logging
```

default: 1

```perl
SecAction "id:22000020,phase:1,nolog,pass,t:none,setvar:tx.wprs_log_authentications=1"
```

## Test Brute-Force Attack
Following a brute-force attack test using wpscan, against the admin user.
The WPRS ban the attacker IP and blocks all requests after 5 failed login:

[![asciicast](https://asciinema.org/a/192223.png)](https://asciinema.org/a/192223)

## conf
### 01-SETUP.conf
```
# -=[ Rule 22000000: Client IP Address ]=-
# ----------------------------------------
# This rule set the "real" client IP Address. This usually is %{REMOTE_ADDR}
# but when you are behind CloudFlare or a Load Balancer, the user's IP Address
# is inside a header parameter like X-Forwarded-For, or True-Client-IP,
# or CF-Connecting-IP for CloudFlare. See the 01-SETUP.conf file for more information:
#
# set client ip from REMOTE_ADDR
#SecAction "phase:1,id:22000000,nolog,pass,t:none,setvar:tx.wprs_client_ip=%{REMOTE_ADDR}"
#
# Using CloudFlare:
# Set client ip from CF-Connecting-IP
# ------------------------------------
#SecAction "phase:1,id:22000000,nolog,pass,t:none,setvar:tx.wprs_client_ip=%{REQUEST_HEADERS:CF-Connecting-IP}"
#
# Using a load balancer (like DigitalOcean):
# set client ip from x-forwarded-for
# ------------------------------------------
#SecAction "phase:1,id:22000000,nolog,pass,t:none,setvar:tx.wprs_client_ip=%{REQUEST_HEADERS:X-Forwarded-For}"


# -=[ Rule 22000004: Enable / Disable Brute-force mitigation ]=-
# When wprs_check_bruteforce variable is set to 1, the WPRS will enable all
# brute-force mitigation rules. More information at 03-BRUTEFORCE.conf file.
#
# setvar:tx.wprs_check_bruteforce=1  =  brute-force mitigation enabled
# setvar:tx.wprs_check_bruteforce=0  =  brute-force mitigation disabled
#
# default: 1
#
#SecAction "id:22000004,phase:1,nolog,pass,t:none,setvar:tx.wprs_check_bruteforce=1"


# -=[ Rule 22000005: Time Span ]=-
# How many seconds the login counter will be incremented
# on each login attempt on /wp-login.php. For example, if you
# want to increment the login attempt counter for a 10 minutes span:
#
# setvar:tx.wprs_bruteforce_timespan=600
#
# default: 120 (2 minutes)
#
#SecAction "id:22000005,phase:1,nolog,pass,t:none,setvar:tx.wprs_bruteforce_timespan=120"


# -=[ Rule 22000010: Threshold ]=-
# This rule set how many login attempts (inside the time span period) WPRS will accepts before ban.
# For example, if you set this to 10, WPRS will ban the user at the 11th attempt.
#
# setvar:tx.wprs_bruteforce_threshold=10
#
# default: 5
#
#SecAction "id:22000010,phase:1,nolog,pass,t:none,setvar:tx.wprs_bruteforce_threshold=5"


# -=[ Rule 22000015: Ban period ]=-
# This rule set for how long a user will be banned if a brute-force attempt is detected.
# For example, if you want to block a user for 5 mins you'll set this to 300:
#
# setvar:tx.wprs_bruteforce_banperiod=300
#
# default: 300
#
#SecAction "id:22000015,phase:1,nolog,pass,t:none,setvar:tx.wprs_bruteforce_banperiod=300"


# -=[ Rule 22000020: Log authentication events ]=-
# This rule enable or disable the logging of authentication events.
# If you enable this, each time a user login on /wp-login.php a log is produced.
#
# setvar:tx.wprs_log_authentications=1 = enables logging
# setvar:tx.wprs_log_authentications=0 = disables logging
#
# default: 1
#
#SecAction "id:22000020,phase:1,nolog,pass,t:none,setvar:tx.wprs_log_authentications=1"


# -=[ Rule 22000025: XMLRPC ]=-
# This rule enable or disable access on xmlrpc.php script.
# Usually many users doesn't use the xmlrpc.php but they leave it
# active, and this could lead to a brute-force amplification attacks.
#
# setvar:tx.wprs_allow_xmlrpc=1 = allows reuests to xmlrpc.php
# setvar:tx.wprs_allow_xmlrpc=0 = blocks reuests to xmlrpc.php
#
# default: 1
#
#SecAction "id:22000025,phase:1,nolog,pass,t:none,setvar:tx.wprs_allow_xmlrpc=1"


# -=[ Rule 22000030: User Enumeration ]=-
# This rule enable or disable requests like "/?author=1".
# An attacker could enumerate all active users by incrementing
# the author parameter.
#
# setvar:tx.wprs_allow_user_enumeration=1 = allows request like /?author=1
# setvar:tx.wprs_allow_user_enumeration=0 = blocks request like /?author=1
#
# default: 1
#
#SecAction "id:22000030,phase:1,nolog,pass,t:none,setvar:tx.wprs_allow_user_enumeration=1"


# -=[ Rule 22000035: DoS Attack ]=-
# This rule enable or disable protection against DoS attacks.
# For example prevent CVE-2018-6389.
#
# setvar:tx.wprs_check_dos=1 = enable DoS protection
# setvar:tx.wprs_check_dos=0 = disable DoS protection
#
# default: 1
#
#SecAction "id:22000035,phase:1,nolog,pass,t:none,setvar:tx.wprs_check_dos=1"
```
### 02-INITIALIZATION.conf
```
SecRule &tx:wprs_client_ip "@eq 0" \
  "phase:1,\
  id:22000100,\
  pass,\
  nolog,\
  setvar:tx.wprs_client_ip=%{REMOTE_ADDR}"

SecRule &tx:wprs_bruteforce_timespan "@eq 0" \
  "phase:1,\
  id:22000101,\
  pass,\
  nolog,\
  setvar:tx.wprs_bruteforce_timespan=120"

SecRule &tx:wprs_bruteforce_threshold "@eq 0" \
  "phase:1,\
  id:22000102,\
  pass,\
  nolog,\
  setvar:tx.wprs_bruteforce_threshold=5"

SecRule &tx:wprs_bruteforce_banperiod "@eq 0" \
  "phase:1,\
  id:22000103,\
  pass,\
  nolog,\
  setvar:tx.wprs_bruteforce_banperiod=300"

SecRule &tx:wprs_log_authentications "@eq 0" \
  "phase:1,\
  id:22000104,\
  pass,\
  nolog,\
  setvar:tx.wprs_log_authentications=1"

SecRule &tx:wprs_check_bruteforce "@eq 0" \
  "phase:1,\
  id:22000105,\
  pass,\
  nolog,\
  setvar:tx.wprs_check_bruteforce=1"

SecRule &tx:wprs_allow_xmlrpc "@eq 0" \
  "phase:1,\
  id:22000106,\
  pass,\
  nolog,\
  setvar:tx.wprs_allow_xmlrpc=1"

SecRule &tx:wprs_allow_user_enumeration "@eq 0" \
  "phase:1,\
  id:22000107,\
  pass,\
  nolog,\
  setvar:tx.wprs_allow_user_enumeration=1"

SecRule &tx:wprs_check_dos "@eq 0" \
  "phase:1,\
  id:22000108,\
  pass,\
  nolog,\
  setvar:tx.wprs_check_dos=1"

SecAction \
  "id:22000199,\
   phase:1,\
   nolog,\
   pass,\
   t:none,\
   setvar:'tx.wprs_version=WPRS/1.1'"
```
### 03-BRUTEFORCE.conf
```
#tx.wprs_bruteforce_timespan
#tx.wprs_bruteforce_banperiod
#tx.wprs_bruteforce_threshold

SecRule tx:wprs_check_bruteforce "@eq 0" \
  "phase:1,\
  id:22100001,\
  pass,\
  nolog,\
  skipAfter:END_WPRS_BRUTEFORCE"

SecRule tx:wprs_check_bruteforce "@eq 0" \
  "phase:2,\
  id:22100002,\
  pass,\
  nolog,\
  skipAfter:END_WPRS_BRUTEFORCE"

SecRule tx:wprs_check_bruteforce "@eq 0" \
  "phase:3,\
  id:22100003,\
  pass,\
  nolog,\
  skipAfter:END_WPRS_BRUTEFORCE"

SecMarker BEGIN_WPRS_BRUTEFORCE

SecAction "phase:1,id:22100011,nolog,pass,initcol:ip=%{tx.wprs_client_ip}"

SecRule REQUEST_METHOD "^POST$" "phase:2,id:22100012,t:uppercase,nolog,pass,chain"
  SecRule REQUEST_FILENAME "^/wp\-login\.php$" "phase:2,id:22100012,nolog,chain"
    SecRule &IP:wprs_login_attempt "@eq 0" "id:22100012,nolog,chain"
      SecRule &ARGS_POST_NAMES:log "@ge 1" "phase:2,id:22000012,\
        log,\
      	rev:'1',\
      	severity:'6',\
      	maturity:'9',\
      	accuracy:'9',\
      	ver:'%{tx.wprs_version}',\
      	tag:'wordpress',\
      	tag:'login',\
        skipAfter:END_WPRS_LOGIN_INCREMENT,\
        setvar:ip.wprs_login_attempt=1,\
      	expirevar:ip.wprs_login_attempt=%{tx.wprs_bruteforce_timespan},\
      	logdata:'Count: %{ip.wprs_login_attempt} / Timespan: %{tx.wprs_bruteforce_timespan} / User: %{ARGS_POST:log}',\
        msg:'WordPress: Login Attempt'"

SecMarker BEGIN_WPRS_LOGIN_INCREMENT

SecRule REQUEST_METHOD "^POST$" "phase:2,id:22100013,t:uppercase,nolog,pass,chain"
  SecRule REQUEST_FILENAME "^/wp\-login\.php$" "phase:2,id:22100013,nolog,chain"
    SecRule IP:wprs_login_attempt "@lt %{tx.wprs_bruteforce_threshold}" "id:22100013,nolog,chain"
      SecRule IP:wprs_login_attempt "@ge 1" "id:22100013,nolog,chain"
        SecRule &ARGS_POST_NAMES:log "@ge 1" "phase:2,id:22000013,\
          log,\
      	  rev:'1',\
      	  severity:'INFO',\
      	  maturity:'5',\
      	  accuracy:'6',\
      	  ver:'%{tx.wprs_version}',\
      	  tag:'wordpress',\
      	  tag:'login',\
          setvar:ip.wprs_login_attempt=+1,\
          logdata:'Count: %{ip.wprs_login_attempt} / Timespan: %{tx.wprs_bruteforce_timespan} / User: %{ARGS_POST:log}',\
          msg:'WordPress: Login Attempt'"

SecMarker END_WPRS_LOGIN_INCREMENT

#Ban IP if login attempts == bruteforce threshold
SecRule IP:wprs_login_attempt "@eq %{tx.wprs_bruteforce_threshold}" "id:22100014,log,block,\
  setvar:ip.wprs_login_attempt=+1,\
  setvar:ip.wprs_bruteforce_banuntil=%{TIME_EPOCH},\
  setvar:ip.wprs_bruteforce_banuntil=+%{tx.wprs_bruteforce_banperiod},\
  rev:'1',\
  severity:'WARNING',\
  maturity:'5',\
  accuracy:'6',\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'login',\
  logdata:'Ban IP Address %{tx.wprs_client_ip} until timestamp %{ip.wprs_bruteforce_banuntil}',\
  msg:'WordPress: Too many login attempts'"

#Too many logins attempts
SecRule IP:wprs_login_attempt "@gt %{tx.wprs_bruteforce_threshold}" "id:22100016,log,block,\
  rev:'1',\
  severity:'CRITICAL',\
  maturity:'5',\
  accuracy:'6',\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'login',\
  logdata:'Blocked IP Address %{tx.wprs_client_ip} until timestamp %{ip.wprs_bruteforce_banuntil}',\
  msg:'WordPress: Too many login attempts'"

#Remove IP from Ban status if ban period expired
SecRule IP.wprs_bruteforce_banuntil "@lt %{TIME_EPOCH}" "id:22100015,log,pass,\
  setvar:ip.wprs_login_attempt=0,\
  setvar:ip.wprs_bruteforce_banuntil=9999999999,\
  rev:'1',\
  severity:'INFO',\
  maturity:'5',\
  accuracy:'6',\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'login',\
  logdata:'IP: %{tx.wprs_client_ip}',\
  msg:'WordPress: Ban Expired'"



SecMarker END_WPRS_BRUTEFORCE
```
### 04-EVENTS.conf
```
#Log relevant events

SecRule tx:wprs_log_authentications "@eq 0" "phase:1,id:22110001,nolog,pass,\
  skipAfter:END_WPRS_LOG_AUTH"

SecMarker BEGIN_WPRS_LOG_AUTH

SecRule &RESPONSE_HEADERS:Set-Cookie "@gt 1" "phase:3,id:22110011,nolog,chain,pass"
  SecRule RESPONSE_HEADERS:Location "@rx .*admin.*" "id:22110011,t:lowercase,nolog,chain"
    SecRule REQUEST_METHOD "^POST$" "id:22110011,t:uppercase,nolog,chain"
      SecRule REQUEST_FILENAME "^/wp\-login\.php" "id:22110011,t:lowercase,\
        log,\
        rev:'1',\
        severity:'6',\
        maturity:'9',\
        accuracy:'9',\
        ver:'%{tx.wprs_version}',\
        tag:'wordpress',\
        tag:'login',\
        logdata:'Username: %{ARGS_POST:log}',\
        msg:'WordPress: User logged in'"


# logout:
# - /wp-login.php?action=logout
# - res 302 Found
# - Location: wp-login.php?loggedout=true

SecRule RESPONSE_STATUS "@eq 302" "phase:3,id:22110013,nolog,chain,pass"
  SecRule RESPONSE_HEADERS:Location "@rx wp\-login\.php\?loggedout\=true" "id:22110013,t:lowercase,nolog,chain"
    SecRule ARGS:action "^logout$" "id:22110013,t:lowercase,nolog,chain"
      SecRule REQUEST_FILENAME "^/wp\-login\.php" "id:22110013,t:lowercase,\
        log,\
        rev:'1',\
        severity:'6',\
        maturity:'9',\
        accuracy:'9',\
        ver:'%{tx.wprs_version}',\
        tag:'wordpress',\
        tag:'logout',\
        msg:'WordPress: User logged out'"

SecRule &RESPONSE_HEADERS:Set-Cookie "@eq 1" "phase:3,id:22110014,nolog,chain,pass"
  SecRule &RESPONSE_HEADERS:Location "@eq 0" "id:22110014,nolog,chain"
    SecRule REQUEST_METHOD "^POST$" "id:22110014,t:uppercase,nolog,chain"
      SecRule &ARGS_POST_NAMES:log "@ge 1" "id:22110014,t:lowercase,nolog,chain"
        SecRule &ARGS_POST_NAMES:pwd "@ge 1" "id:22110014,t:lowercase,nolog,chain"
          SecRule REQUEST_FILENAME "^/wp\-login\.php" "id:22110014,t:lowercase,\
            log,\
            rev:'1',\
            severity:'6',\
            maturity:'9',\
            accuracy:'9',\
            ver:'%{tx.wprs_version}',\
            tag:'wordpress',\
            tag:'login',\
            tag:'failed',\
            logdata:'Login failed with username: %{ARGS_POST:log}',\
            msg:'WordPress: Login failed'"

SecMarker END_WPRS_LOG_AUTH
```

### 05-HARDENING.conf
```
SecRule REQUEST_FILENAME "^/wp\-includes(/.*\.php(|[\/].*)|(|\/))$" "phase:1,id:22200001,\
  t:lowercase,t:normalizePath,t:trim,\
  block,\
  log,\
  rev:'1',\
  severity:'6',\
  maturity:'9',\
  accuracy:'9',\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'includes',\
  logdata:'Request Filename %{REQUEST_FILENAME}',\
  msg:'WordPress: /wp-includes access attempt'"

#wp-content/*.txt
SecRule REQUEST_FILENAME "^/wp\-content(/.*\.txt(|[\/].*)|(|\/))$" "phase:1,id:22200002,\
  t:lowercase,t:normalizePath,t:trim,\
  block,\
  log,\
  rev:'1',\
  severity:'6',\
  maturity:'9',\
  accuracy:'9',\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'includes',\
  logdata:'Request Filename %{REQUEST_FILENAME}',\
  msg:'WordPress: TXT /wp-content access attempt'"

#wp-admin/ sensitive files
SecRule REQUEST_FILENAME "^/wp-admin/(?:install|includes)" "phase:1,id:22200003,\
  t:lowercase,t:normalizePath,t:trim,\
  block,\
  log,\
  rev:'1',\
  severity:'6',\
  maturity:'9',\
  accuracy:'9',\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'includes',\
  logdata:'Request Filename %{REQUEST_FILENAME}',\
  msg:'WordPress: File /wp-admin access attempt'"

SecRule REQUEST_FILENAME "^/(?:readme|license)\." "phase:1,id:22200004,\
  t:lowercase,t:normalizePath,t:trim,\
  block,\
  log,\
  rev:'1',\
  severity:'6',\
  maturity:'9',\
  accuracy:'9',\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'includes',\
  logdata:'Request Filename %{REQUEST_FILENAME}',\
  msg:'WordPress: Readme or License file access attempt'"


SecRule tx:wprs_allow_xmlrpc "@eq 1" \
  "phase:1,\
  id:22200013,\
  pass,\
  nolog,\
  skipAfter:END_WPRS_XMLRPC"

SecMarker BEGIN_WPRS_XMLRPC

SecRule REQUEST_FILENAME "^/xmlrpc\.php" "phase:1,id:22200015,\
  t:lowercase,t:normalizePath,t:trim,\
  block,\
  log,\
  rev:'1',\
  severity:'6',\
  maturity:'9',\
  accuracy:'9',\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'xmlrpc',\
  logdata:'Request Filename %{REQUEST_FILENAME}',\
  msg:'WordPress: /xmlrpc.php access attempt'"

SecMarker END_WPRS_XMLRPC

SecRule tx:wprs_allow_user_enumeration "@eq 1" \
  "phase:1,\
  id:22200017,\
  pass,\
  nolog,\
  skipAfter:END_WPRS_USER_ENUMERATION"

SecMarker BEGIN_WPRS_USER_ENUMERATION

SecRule REQUEST_URI "(author\=[0-9]+)" "phase:1,id:22200029,\
  t:lowercase,t:urlDecode,t:trim,\
  block,\
  log,\
  rev:'1',\
  severity:'6',\
  maturity:'9',\
  accuracy:'9',\
  capture,\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'enumeration',\
  logdata:'Detected on %{TX:1}',\
  msg:'WordPress: User enumeration'"

SecRule REQUEST_FILENAME "^(/wp\-json/wp/v[0-9]+/users)" "phase:1,id:22200033,\
  t:lowercase,t:urlDecode,t:trim,\
  block,\
  log,\
  rev:'1',\
  severity:'6',\
  maturity:'9',\
  accuracy:'9',\
  capture,\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'enumeration',\
  logdata:'Detected on %{TX:1}',\
  msg:'WordPress: User enumeration'"

SecMarker END_WPRS_USER_ENUMERATION

SecRule tx:wprs_check_dos "@eq 0" \
  "phase:1,\
  id:22200036,\
  pass,\
  nolog,\
  skipAfter:END_WPRS_DOS"

SecMarker BEGIN_WPRS_DOS

SecRule REQUEST_URI "@rx ^/wp\-admin/(load\-styles|load\-scripts)\.php.*load\[\]\=([^&,]*,){20,}" "phase:1,id:22200039,\
  t:lowercase,t:urlDecode,t:trim,t:normalizePath,t:removeWhitespace,\
  block,\
  log,\
  rev:'1',\
  severity:'6',\
  maturity:'9',\
  accuracy:'9',\
  capture,\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'dos',\
  tag:'cve-2018-6389',\
  logdata:'Detected on script: %{TX:1}.php',\
  msg:'WordPress: DoS Attack Attempt'"

SecRule REQUEST_URI "@rx ^/(wp-cron\.php)" "phase:1,id:22200040,\
  t:lowercase,t:urlDecode,t:trim,t:normalizePath,t:removeWhitespace,\
  block,\
  log,\
  rev:'1',\
  severity:'6',\
  maturity:'9',\
  accuracy:'9',\
  capture,\
  ver:'%{tx.wprs_version}',\
  tag:'wordpress',\
  tag:'dos',\
  tag:'cve-2018-6389',\
  logdata:'Detected on script: %{TX:1}',\
  msg:'WordPress: DoS Attack Attempt'"


SecMarker END_WPRS_DOS
```
