Websites hosted on S3 need a cloudfront distribution in order to support SSL.

## 1. create a cloudfront distribution
1. Start a new cloudfront distribution
1. Origin section: Origin domain --> choose S3 website endpoint (example cms.footlight.io.s3-website.ca-central-1.amazonaws.com)
1. Settings section: Alternate domain name (CNAME) --> Add your domain (example cms.footlight.io)
1. Settings section: Custom SSL certificate --> choose a certificate that covers the subdomain (create new if needed).
1. Settings section: Default root object --> set to the default page (index.html).
1. Web Application Firewall (WAF) section: Enable security protections 
1. Default cache behaviour section: select "Redirect HTTP to HTTPS"

## 2. create a custom error page in the cloudfront distribution
Our React App does all routing internally using Javascript. To prevent cloudfront from throwing a 403 when the path does not exist, we need to create a custom error page that redirects to index.html.
1. In the CloudFront distribution, create a new Error Page.
1. Select 403 HTTP error code
1. Select Customize error response.
2. Set the "Response page path" to /index.html and HTTP Response code to 200:OK.
1. Create an invalidation to make this new error page take effect.

## 3. change cname to point to the new cloudfront distribution
1. login to edit the dns records
1. Change the cname from the S3 bucket to the cloudfront distribution (example dcjioohsz7nq.cloudfront.net)

## 4. Add a cloudfront invalidation to the deploy scripts in Github

Example yaml workflow:
```
steps:
      - name: checkout
        uses: actions/checkout@v2
        
      - name: setup node
        run: npm install
        
      - name: build
        run: npm run build:production
        
      # Upload to S3
      - name: sync s3
        run: aws s3 sync ./build s3://${{env.WEBHOSTING_BUCKET_NAME}}/ --acl public-read --delete --exclude index.html

      - name: set cache-control on index.html 
        run: aws s3 cp ./build/index.html s3://${{env.WEBHOSTING_BUCKET_NAME}}/index.html --metadata-directive REPLACE --cache-control max-age=0,s-maxage=86400 --acl public-read --content-type text/html

      # Invalidate CloudFront (this action)
      - name: Invalidate CloudFront
        uses: chetan/invalidate-cloudfront-action@v2
        env:
          DISTRIBUTION: E3S97I9K4Q2UXB
          PATHS: "/*"
```