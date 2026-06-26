Set Up Steps from Scratch
==============

How to set up GraphDB on Lightsail from scratch.  For details, see the sections below.

1. Create a new Ubuntu instance on Lightsail
2. Set up firewall rules (see below)
1. Install Docker
1. Install GraphDB using `docker-compose` (see https://github.com/culturecreates/graphdb-docker-compose). The image is on Docker's [culture creates corporate account](https://hub.docker.com/repository/docker/culturecreatesorg/graphdb).
1. Install Nginx
1. Install SSL certificate using Automated Webroot Mode
1. Configure Nginx to point to GraphDB for both regular and SSL traffic
1. Create 'artsdata' repository in GraphDB and load data dump 
  - Create using artsdata-config.ttl (300 seconds Query timeout, 10000 limit query results, OWL-Horst, enable context index)
  - Be sure to load ontologies using config `owlim:imports “https://schema.org/version/latest/schemaorg-current-http.nq”;` See [GraphDB article](https://graphdb.ontotext.com/documentation/9.6/free/delete-optimisations.html) 
  - Load latest data dump from [S3](https://ca-central-1.console.aws.amazon.com/s3/buckets/artsdata-backups?region=ca-central-1&bucketType=general&tab=objects) (.brf works best)


LightSail Firewall
=============

The simplest way to run GraphDB is without Nginx and HTTPS. Open a Custom TCP port:7200 and use the public IP address with port to run the workbench.

To use GraphDB with SSL you must set up an HTTPS rule and configure Nginx proxy_pass.

Setup IPv4 rules:

- HTTP  TCP port:80
- HTTPS TCP port:443

A static IP address should be used for public, and the private IP is used in the Nginx config.

Nginx
======

Reference [tutorial](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04)

Check the config
`$ cat /etc/nginx/sites-available/db.artsdata.ca.conf `

```
# 1. Map blocks remain globally defined at the very top
map $http_user_agent $artsdata_timeout {
    "~artsdata\.ca" 300;
    default 5;
}

map "$request_method|$uri" $timeout_append {
    default "";
    ~^GET\|/repositories/artsdata$ "&timeout=$artsdata_timeout";
}

# 2. HTTP Server Block (Handles Certbot challenges + redirects everything else)
server {
    listen 80;
    server_name db.artsdata.ca;

    # Set max request size to fix 413 Request Entity Too Large

    client_max_body_size 10M;

    # ACME challenge path for automated Let's Encrypt renewals
    location /.well-known/acme-challenge/ {
        root /var/www/html;
        allow all;
    }
    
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
        add_header X-Content-Type-Options nosniff; #Prevents mime sniffings
        add_header Referrer-Policy "origin"; #Idk what this actually does";
    }

}

# 3. HTTPS Server Block (Securely handles application traffic)
server {
    listen 443 ssl; # Cleaned up modern syntax
    server_name db.artsdata.ca;

    # SSL configuration
    ssl_certificate /etc/letsencrypt/live/db.artsdata.ca/fullchain.pem; 
    ssl_certificate_key /etc/letsencrypt/live/db.artsdata.ca/privkey.pem; 
    
    ssl_session_cache    builtin:1000  shared:SSL:10m;
    ssl_protocols        TLSv1.2 TLSv1.3; # Removed insecure TLSv1 and v1.1
    ssl_ciphers          HIGH:!aNULL:!eNULL:!EXPORT:!CAMELLIA:!DES:!MD5:!PSK:!RC4;
    ssl_prefer_server_ciphers on;

    access_log            /var/log/nginx/db.artsdata.ca.access.log;
    client_max_body_size 10M;

    # Serve robots.txt directly
    location = /robots.txt {
        alias /var/www/html/robots.txt;
        access_log off;
        log_not_found off;
    }

    # Specialized repository timeout location block
    location = /repositories/artsdata {
        proxy_set_header        Host $host;
        proxy_set_header        X-Real-IP $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header        X-Forwarded-Proto $scheme;

        proxy_pass http://localhost:7200$uri?$args$timeout_append;

        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload";
        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";
        add_header Referrer-Policy "origin";
    }
    
    # Catch-all proxy location block
    location / {
        proxy_set_header        Host $host;
        proxy_set_header        X-Real-IP $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header        X-Forwarded-Proto $scheme;

        proxy_pass http://localhost:7200;

        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload";
        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";
        add_header Referrer-Policy "origin"; 
    }
}
```

GraphDB Accounts
=======
 Set up accounts using existing secret passwords (not the default 'root' password) so the applications will be able to continue working:
1. artsdata-api
1. artsdata-recon
1. admin
1. Optional individual admin accounts

Applications using the artsdata-api user account include:
- Artsdata API server (artsdata-api repo in Github - check rails credentials.yml.enc)
- Nebula (nebula repo in Github - check rails credentials.yml.enc)

In the past, the Data-to-RDF spreadsheet plugin was used as well; this has been discontinued.

Complete the setup by activating security and unauthorized edits:
1. Turn on "security"
2. Turn on "free access" and configure Free Access Settings to make the artsdata repository "read only"

Automated Let's Encrypt SSL Certificates (Hands-Off)
====================================================
We use the Certbot Webroot plugin via Nginx Port 80 to fully automate SSL renewals. This bypasses the need to touch GoDaddy DNS records altogether. Certbot's background timer runs twice daily, automatically renewing the certificates when they are within 30 days of expiration.

One-Time Automation Setup Steps
1. Create the webroot verification directory:
```
sudo mkdir -p /var/www/html
```

2. Apply the updated Nginx configuration file (ensuring the /.well-known/acme-challenge/ location path exists on port 80), then check and reload Nginx:
```
sudo nginx -t
sudo systemctl reload nginx
```

3. Generate the initial certificate (or migrate a manual setup) into automated webroot mode:
```
sudo certbot certonly --webroot -w /var/www/html -d db.artsdata.ca --force-renewal
```

4. Create a background Deployment Hook so Nginx automatically reloads memory when Certbot updates files in the future:
```
sudo nano /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```
Paste the following inside:
```
#!/bin/bash
systemctl reload nginx
```
Save (Ctrl+O, Enter, Ctrl+X) and make the hook script executable:
```
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

Steps to Verify and Test the Automation
* Verify the Background Timer Configuration:
Ensure the system scheduler is up and running:
```
systemctl status certbot.timer
```
_Expected Output: The status should show Active: active (waiting) along with a time indicator for the next scheduled automated run._
* Run an End-to-End Simulation Test:
Simulate a renewal task to confirm Nginx, directory mappings, and Certbot communicate perfectly without manual intervention:
```
sudo certbot renew --dry-run
```
_Expected Output: The process should pass without requesting GoDaddy input and conclude with: "Congratulations, all simulated renewals succeeded"._

How the Auto-Renewal Infrastructure Works
-----------------------------------------

Understanding the underlying automation components helps troubleshoot the infrastructure in the future without guessing. The system relies on three distinct layers working together:

1. The Trigger: Systemd Timers
Instead of classic, brittle cron jobs, modern Certbot installations utilize a native system daemon scheduler called a Systemd Timer.

What it does: It wakes up twice every 24 hours at randomized intervals. This prevents Let's Encrypt's global servers from getting hit by thousands of renewal requests at the exact same second.

The Logic: It inspects the cryptographic file contents inside /etc/letsencrypt/live/db.artsdata.ca/. If the certificate expiration timestamp is more than 30 days away, Certbot immediately goes back to sleep and does nothing. If it is under 30 days, it triggers Phase 2.

2. The Verification: The HTTP-01 Webroot Process
When a renewal is required, Certbot switches to your pre-configured Nginx workspace path:

Token Creation: Certbot generates a temporary cryptographic token string and places it safely inside /var/www/html/.well-known/acme-challenge/.

The Validation Reach: Let's Encrypt sends an HTTP request to http://db.artsdata.ca/.well-known/acme-challenge/<token>.

Nginx's Role: Because of the dedicated location block matching this path on Port 80, Nginx instantly catches the request and routes it to the local /var/www/html/ directory, exposing the token file.

The Handshake: Let's Encrypt reads the token, validates domain ownership, and signs the brand new 90-day certificates onto your GraphDB Lightsail storage volume.

3. The Execution: The Deploy Hook
Writing the fresh certificate files to the disk isn't enough; active Nginx configurations read these files into system RAM on application boot.

The Problem: If Nginx isn't told to reload, it will continue to serve the expired cached certificate held in its RAM, even though the files on disk are new.

The Solution: The reload-nginx.sh script we added to /etc/letsencrypt/renewal-hooks/deploy/ acts as an event listener. It runs only after a renewal event successfully concludes. It executes a safe, zero-downtime systemctl reload nginx, replacing the cached configuration in worker memory seamlessly without dropping any live GraphDB user connections.


Manually renew Let's Encrypt SSL Certificates (No more required)
=========================

### Pre-requisites: 

- Login credentials to AWS LightSail to manage GraphDB Instance in production.
- Login credentials for GoDaddy to manage DNS for artsdata.ca

 
AFAIK, Certbot doesn’t currently have a GoDaddy DNS plugin, so until we move out of GoDaddy we need to renew SSL Certificates with a manual interactive session.  The command  `$ sudo certbot renew` does not work even if `$ sudo systemctl status certbot.timer` looks like the autorenew timer is correctly set up.

Steps to manually renew SSL Certifications ()
------------

1. SSH to the LightSail instance hosting GraphDB https://lightsail.aws.amazon.com/ls/webapp/home/instances
1. `$ sudo certbot -d db.artsdata.ca --manual --preferred-challenges dns certonly`
1. Copy the _acme-challenge.db.artsdata.ca value
1. Log in to GoDaddy to edit the artsdata.ca DNS
1. Edit the TXT record _acme-challenge.db by pasting the value of the challenge
1. Check with  `$ dig @8.8.8.8 TXT _acme-challenge.db.artsdata.ca `
1. Press Enter in the LightSail session to continue.
1. Wait for a confirmation that everything is updated
1. Restart Nginx `$ sudo systemctl reload nginx` to see the certificate expiry date change in your web browser (clear browser cache)


