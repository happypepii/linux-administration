[Here](https://pbs.twimg.com/media/FVYqPKiUsAAnkgu.jpg) is an image capturing the basic relationship of the main components from the `M*A` soup :-)

# `/etc/postfix/main.cf`[](#etcpostfixmaincf)

```
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain = $myhostname
smtpd_recipient_restrictions = 
  permit_mynetworks,
  permit_sasl_authenticated,
  reject_unauth_destination
```