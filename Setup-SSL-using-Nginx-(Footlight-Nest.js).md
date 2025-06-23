SSL on LightSail instance
===================
Configure DNS
1. Assign a static IP to the Lightsail instance
2. Create an A record in the DNS pointing to the Lightsail static IP
3. Test with `dig @8.8.8.8 A staging.api.footlight.io`

Install certbot,  generate certificates and enable auto renewal
1. SSH into the Lightsail instance.
2. Install certbot if it is not already installed.
3. Run certbot using `sudo certbot certonly --standalone`
4. Check if the auto renewal is enabled. Run the command `sudo systemctl list-timers` and check if the list contains snap.certbot.renew.service with next renewal time.

Install nginx and configure HTTPs and HTTP to HTTPS redirections.
1. Run sudo apt update
2. Run sudo apt install nginx
3. sudo nano /etc/nginx/sites-available/yourdomain.com ¸
4. Configure nginx: `sudo nano /etc/nginx/sites-available/your.domain.com` # <--- Replace your.domain.com with your domain 

5. Create a Symlink: sudo ln -s /etc/nginx/sites-available/yourdomain.com /etc/nginx/sites-enabled/ # --> replace your.domain.com by your doamin
6. Test nginx: sudo nginx -t
7. Restart nginx: sudo systemctl restart nginx 
9. Test the certificate in a browser.