CiviForm has a zero downtime deployment process, but there may arise rare instances when a `Down for Maintenance` page external to the application may be useful.

For this you can use an S3 bucket to host a static website.

## High level steps

> [!IMPORTANT]
> Make sure the Bucket name matches the Hosted Zone Name in Route 53.

> [!NOTE]
> SSL is not supported

[Set the Bucket Policy to Public](https://docs.aws.amazon.com/AmazonS3/latest/userguide/website-hosting-custom-domain-walkthrough.html#add-bucket-policy-root-domain)

> [!CAUTION]
> This contents of this bucket are completely public. Do not store private files.

[Configure Route 53 to have the A record point to the S3 website](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/RoutingToS3Bucket.html#routing-to-s3-bucket-configuring)

When done with downtime you just swap the A record back to CiviForm apps load balancer.