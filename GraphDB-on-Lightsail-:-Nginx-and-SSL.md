Setup Steps from Scratch
==============

How to setup GraphDB on Lightsail from scratch.  For details see the sections below.

1. Create new Ubuntu instance on Lightsail
2. Setup firewall rules (see below)
1. Install Docker
1. Install GraphDB using `docker-compose` (see https://github.com/culturecreates/graphdb-docker-compose). The image is on Docker's [culture creates corporate account](https://hub.docker.com/repository/docker/culturecreatesorg/graphdb).
1. Install Nginx
1. Install SSL certificate
1. Configure Nginx to point to GraphDB for both regular and SSL traffic
1. Create 'artsdata' repository in GraphDB and load data dump 
  - create using artsdata-config.ttl (300 seconds Query timeout, 10000 limit query results, OWL-Horst, enable context index)
  - be sure to load ontologies using config `owlim:imports “https://schema.org/version/latest/schemaorg-current-http.nq”;` See [GraphDB article](https://graphdb.ontotext.com/documentation/9.6/free/delete-optimisations.html) 
  - load latest data dump from [S3](https://ca-central-1.console.aws.amazon.com/s3/buckets/artsdata-backups?region=ca-central-1&bucketType=general&tab=objects) (.brf works best)


LightSail Firewall
=============

The simplest way to run GraphDB is without Nginx and HTTPS. Open a Custom TCP port:7200 and use the public IP address with port to run the workbench.

To use GraphDB with SSL you must setup an HTTPS rule and configure Nginx proxy_pass.

Setup IPv4 rules:

- HTTP  TCP port:80
- HTTPS TCP port:443

A static IP address should be used for public and the private IP is used in the Nginx config.

Nginx
======

Reference [tutorial](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04)

Check the config
`$ cat /etc/nginx/sites-available/db.artsdata.ca.conf `

```
map $http_user_agent $artsdata_timeout {
    "~artsdata\.ca" 300;
    default 5;
}

# Map to determine if timeout should be appended for GET /repositories/artsdata
map "$request_method|$uri" $timeout_append {
    default "";
    ~^GET\|/repositories/artsdata$ "&timeout=$artsdata_timeout";
}

server {
    listen 80;
    server_name db.artsdata.ca;

    # Set max request size to fix 413 Request Entity Too Large

    client_max_body_size 10M;
    
    # Serve robots.txt directly
        # Direct path to the robots.txt file
    location = /robots.txt {
        alias /var/www/html/robots.txt;
        access_log off;
        log_not_found off;
    }
    
 
    location / {

        # Set the proxy headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    
        # Configure which address the request is proxied to
        proxy_pass http://localhost:7200;

        # Set the security headers
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"; #HSTS
        add_header X-Frame-Options DENY; #Prevents clickjacking
        add_header X-Content-Type-Options nosniff; #Prevents mime sniffing
        add_header X-XSS-Protection "1; mode=block"; #Prevents cross-site scripting attacks
        add_header Referrer-Policy "origin"; #Idk what this actually does";
    }

}

server {
    listen 443;
    server_name db.artsdata.ca;

    # SSL configuration
    ssl_certificate /etc/letsencrypt/live/db.artsdata.ca/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/db.artsdata.ca/privkey.pem; # managed by Certbot
    ssl on;
    ssl_session_cache  builtin:1000  shared:SSL:10m;
    ssl_protocols  TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers HIGH:!aNULL:!eNULL:!EXPORT:!CAMELLIA:!DES:!MD5:!PSK:!RC4;
    ssl_prefer_server_ciphers on;

    # Set the access log location
    access_log            /var/log/nginx/db.artsdata.ca.access.log;

    # Set max request size to fix 413 Request Entity Too Large
    client_max_body_size 10M;

    # Serve robots.txt directly
     location = /robots.txt {
        alias /var/www/html/robots.txt;
        access_log off;
        log_not_found off;
    }

    location = /repositories/artsdata {
        # Set the proxy headers
        proxy_set_header        Host $host;
        proxy_set_header        X-Real-IP $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header        X-Forwarded-Proto $scheme;

        proxy_pass http://localhost:7200$uri?$args$timeout_append;

        # Set the security headers
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload";#HSTS
        add_header X-Frame-Options DENY; #Prevents clickjacking
        add_header X-Content-Type-Options nosniff; #Prevents mime sniffing
        add_header X-XSS-Protection "1; mode=block"; #Prevents cross-site scripting attacks
        add_header Referrer-Policy "origin"; #Idk what this actually does";
    }
    
    location / {

        # Set the proxy headers
        proxy_set_header        Host $host;
        proxy_set_header        X-Real-IP $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header        X-Forwarded-Proto $scheme;

        # Configure which address the request is proxied to
        proxy_pass http://localhost:7200;

        # Set the security headers
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload";#HSTS
        add_header X-Frame-Options DENY; #Prevents clickjacking
        add_header X-Content-Type-Options nosniff; #Prevents mime sniffing
        add_header X-XSS-Protection "1; mode=block"; #Prevents cross-site scripting attacks
        add_header Referrer-Policy "origin"; #Idk what this actually does";
    }


}
```

GraphDB Accounts
=======
 Setup accounts using existing secret passwords (not the default 'root' password) so the applications will be able to continue working:
1. artsdata-api
1. artsdata-recon
1. admin
1. optional individual admin accounts

Applications using artsdata-api user account include:
- Artsdata API server (artsdata-api repo in Github - check rails credentials.yml.enc)
- Nebula (nebula repo in Github - check rails credentials.yml.enc)

In the past the Data-to-RDF spreadsheet plugin used is as well but this has been discontinued.

Complete the setup by activating security and unauthorized edits:
1. turn on "security"
2. turn on "free access" and configure Free Access Settings to make the artsdata repository "read only"

Renew Lets Encrypt SSL Certificates
=========================

### Pre-requisites: 

- Login credentials to AWS LightSail to manage GraphDB Instance in production.
- Login credentials for GoDaddy to manage DNS for artsdata.ca

 
AFAIK Certbot doesn’t currently have a GoDaddy DNS plugin, so until we move out of GoDaddy we need to renew SSL Certificates with a manual interactive session.  The command  `$ sudo certbot renew` does not work even if `$ sudo systemctl status certbot.timer` looks like the autorenew timer is correctly setup.

Steps to manually renew SSL Certifications
------------

1. SSH to the LightSail instance hosting GraphDB https://lightsail.aws.amazon.com/ls/webapp/home/instances
1. `$ sudo certbot -d db.artsdata.ca --manual --preferred-challenges dns certonly`
1. Copy the _acme-challenge.db.artsdata.ca value
1. Log in to Godaddy to edit the artsdata.ca DNS
1. Edit the TXT record _acme-challenge.db by pasting the value of the challenge
1. Check with  `$ dig @8.8.8.8 TXT _acme-challenge.db.artsdata.ca `
1. Press Enter in the LightSail session to continue.
1. Wait for a confirmation that everything is updated
1. Restart Nginx `$ sudo systemctl reload nginx` to see the certificate expiry date change in your web browser (clear browser cache)


