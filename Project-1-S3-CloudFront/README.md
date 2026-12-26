
# Static Website Hosting using Amazon S3 and CloudFront

## Objective
Host a static website on Amazon S3 and distribute
it securely using Amazon CloudFront.

## AWS Services
- Amazon S3
- Amazon CloudFront
- Origin Access Control (OAC)

## Configuration
- Region: ap-south-1
- S3 Bucket: aniket-cloudfront-static-2026
- Default Root Object: index.html
- Viewer Protocol: Redirect HTTP to HTTPS
- Origin Access: OAC

## Implementation
1. Created an S3 bucket.
2. Uploaded index.html.
3. Created CloudFront distribution.
4. Configured Origin Access Control.
5. Applied CloudFront bucket policy.
6. Enabled HTTPS redirection.
7. Verified website using distribution URL.

## Testing
- Website accessible through CloudFront.
- HTTPS connection verified.
- S3 bucket remains private.

## Result
Successfully hosted a static website using
Amazon S3 and CloudFront.
