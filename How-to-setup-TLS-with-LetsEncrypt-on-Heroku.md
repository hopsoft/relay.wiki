<a href="https://app.codesponsor.io/link/QMSjMHrtPhvfmCnk5Hbikhhr/hopsoft/relay"><img src="https://app.codesponsor.io/embed/QMSjMHrtPhvfmCnk5Hbikhhr/hopsoft/relay.svg" style="width: 888px; height: 68px;" alt="Sponsor" /></a>

## NOTE: This feature is now offered on Heroku 

https://blog.heroku.com/announcing-automated-certificate-management

### Reference docs

* http://collectiveidea.com/blog/archives/2016/01/12/lets-encrypt-with-a-rails-app-on-heroku
* https://devcenter.heroku.com/articles/ssl

## Instructions

### First Time Setup

1. Install [EFF's](https://www.eff.org/) [certbot](https://github.com/certbot/certbot) utility

  ```sh
  brew install certbot
  ```

1. Start the process of creating the cert... 

  ```sh
  sudo certbot certonly --manual
  ```

  Follow along slowly & pause when you see a message similar to the following

  ```
  Make sure your web server displays the following content at
  http://yourdomain.com/.well-known/acme-challenge/LONG_IDENTIFIER before continuing:

  ANOTHER_LONG_IDENTIFIER
  ```

1. Configure your site to serve the text `ANOTHER_LONG_IDENTIFIER` at http://yourdomain.com/.well-known/acme-challenge/LONG_IDENTIFIER

1. Continue with the certbot wizard... you should see a message similar to

  ```
  IMPORTANT NOTES:
   - Congratulations! Your certificate and chain have been saved at
     /etc/letsencrypt/live/yourdomain.com/fullchain.pem. Your cert will
     expire on ...
  ```

1. Add your cert to Heroku

  ```sh
  sudo heroku certs:add --type sni /etc/letsencrypt/live/yourdomain.com/fullchain.pem /etc/letsencrypt/live/yourdomain.com/privkey.pem
  ```

1. Look for the a message similar to

  ```
  === Your certificate has been added successfully.  Update your application's DNS settings as follows
  Domain          Record Type  DNS Target
  ──────────────  ───────────  ────────────────────────────
  yourdomain.com  CNAME        yourdomain.com.herokudns.com
  ```

1. Update your domain's DNS settings as instructed

### Verification

1. Verify your application is serving your certificate

  ```sh
  openssl s_client -connect yourdomain.com.herokudns.com:443 -servername yourdomain.com
  ```

  ```
  CONNECTED(00000004)
  depth=1 /C=US/O=Let's Encrypt/CN=Let's Encrypt Authority X3
  verify error:num=20:unable to get local issuer certificate
  verify return:0
  ---
  Certificate chain
   0 s:/CN=yourdomain.com
     i:/C=US/O=Let's Encrypt/CN=Let's Encrypt Authority X3
   1 s:/C=US/O=Let's Encrypt/CN=Let's Encrypt Authority X3
     i:/O=Digital Signature Trust Co./CN=DST Root CA X3
  ---
  Server certificate
  -----BEGIN CERTIFICATE-----
  ...
  ```

1. View certificate information

  ```sh
  heroku certs:info
  ```

  ```
  Certificate details:
  Common Name(s): yourdomain.com
  Expires At:     2017-02-21 14:11 UTC
  Issuer:         /C=US/O=Let's Encrypt/CN=Let's Encrypt Authority X3
  Starts At:      2016-11-23 14:11 UTC
  Subject:        /CN=yourdomain.com
  SSL certificate is verified by a root authority.
  ```

1. Verify SSL/TLS is working

  ```sh
  curl -vI https://yourdomain.com
  ```

### Renewal

1. Start the process of renewing the cert...

  ```sh
  sudo certbot certonly --manual -d yourdomain.com
  ```

  Follow along slowly & pause when you see a message similar to the following

  ```
  Make sure your web server displays the following content at
  http://yourdomain.com/.well-known/acme-challenge/LONG_IDENTIFIER before continuing:

  ANOTHER_LONG_IDENTIFIER
  ```

1. Configure your site to serve the text `ANOTHER_LONG_IDENTIFIER` at http://yourdomain.com/.well-known/acme-challenge/LONG_IDENTIFIER

1. Continue with the certbot wizard... you should see a message similar to

  ```
  IMPORTANT NOTES:
   - Congratulations! Your certificate and chain have been saved at
     /etc/letsencrypt/live/yourdomain.com/fullchain.pem. Your cert will
     expire on ...
  ```

1. Update your cert on Heroku

  ```sh
  sudo heroku certs:update /etc/letsencrypt/live/yourdomain.com/fullchain.pem /etc/letsencrypt/live/yourdomain.com/privkey.pem
  ```
