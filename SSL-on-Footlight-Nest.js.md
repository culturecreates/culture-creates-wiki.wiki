SSL on LightSail instance
===================

1. Assign a static IP to the Lightsail instance
1. Create an A record in the DNS pointing to the Lightsail static IP
2. Test with `dig @8.8.8.8 A staging.api.footlight.io`
1. SSH into the LighSail instance
1. Install certbot if not already installed
1. Run certbot using `sudo certbot certonly --standalone`
1. Check that a cron job is setup to renew every 3 months. There is a command with certbot to simulate a renewal.
1. Test the certificate in a browser.