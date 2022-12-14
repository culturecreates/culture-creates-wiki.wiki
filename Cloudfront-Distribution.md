Websites hosted on S3 need a cloudfront distribution in order to support SSL.

## 1. create a cloudfront distribution
1. Start a new cloudfront distribution
1. Origin section: Origin domain --> choose S3 bucket (example cms.footlight.io.s3.ca-central-1.amazonaws.com)
1. Settings section: Alternate domain name (CNAME) --> Add your domain (example cms.footlight.io)
1. Settings section: Custom SSL certificate --> choose a certificate that covers the subdomain (create new if needed).
1. Settings section: Default root object --> set to the default page (index.html).

## 2. change cname to point to the new cloudfront distribution
1. login to edit the dns records
1. Change the cname from the S3 bucket to the cloudfront distribution (example dcjioohsz7nq.cloudfront.net)

## 3. Add a cloudfront invalidation to the deploy scripts in Github