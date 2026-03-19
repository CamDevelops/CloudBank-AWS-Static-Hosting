# CloudBank Static Website Hosting with AWS S3 and CloudFront

## Project Overview

This project demonstrates how to host a static webpage using Amazon S3 and Amazon CloudFront on AWS. The fictional bank used for this project is called CloudBank. The goal was to configure an S3 bucket to serve a static HTML file, resolve a common access issue, and then layer in CloudFront as a global content delivery network to improve performance and distribution.

This project highlights the ability to configure core AWS services, troubleshoot unfamiliar errors through independent research, and build a working cloud-hosted solution from start to finish.

---

## Technologies Used

- Amazon S3 (Simple Storage Service)
- Amazon CloudFront
- Amazon Route 53 (explored, not fully implemented)
- HTML & CSS

---

## Steps Taken

### 1. Create the S3 Bucket

- Navigated to S3 in the AWS Management Console
- Created a new general-purpose S3 bucket and assigned it a name

### 2. Upload the Static HTML File

- Uploaded `cloudbank.html` to the S3 bucket

### 3. Enable Static Website Hosting

- Opened the bucket's Properties tab
- Enabled Static website hosting
- Set `cloudbank.html` as the index document

### 4. Troubleshoot the 403 AccessDenied Error

- Attempted to access the website using the S3 static website endpoint
- Received a `403 Forbidden - AccessDenied` error
- Researched the issue through AWS documentation, Google, and Stack Overflow
- Determined that public access to the bucket was blocked by default

### 5. Enable Public Access

- Navigated to the Permissions tab of the S3 bucket
- Disabled Block all public access

### 6. Apply a Bucket Policy

- Added a JSON bucket policy under the Permissions tab to allow public read access to objects in the bucket
- Example policy structure used:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

- After applying the policy, the webpage loaded successfully in the browser

### 7. Configure CloudFront Distribution

- Created a CloudFront distribution named projectcloudfront
- Set the S3 bucket as the origin
- Disabled the S3 static website hosting block to allow CloudFront to serve content directly
- Deployed the distribution and accessed the site through the CloudFront domain

### 8. Route 53 Custom Domain (Explored, Not Implemented)

- Explored the option of adding a custom domain through Route 53
- Decided not to proceed due to free account limitations
- This step would involve creating a hosted zone, pointing a domain to the CloudFront distribution, and optionally adding an SSL certificate through AWS Certificate Manager

---

## What This Project Demonstrates

- Configuring an S3 bucket for static website hosting
- Understanding and resolving a 403 access error through research and documentation
- Writing and applying an S3 bucket policy
- Setting up a CloudFront distribution to deliver content globally
- Knowing when and how to search for solutions to unfamiliar AWS issues

---

## Screenshots

Screenshots documenting each step of the project are stored in the `/screenshots` folder.

screenshots to include:

- S3 bucket creation
- Uploaded `cloudbank.html` file in the bucket
- Static website hosting enabled under Properties
- The 403 AccessDenied error in the browser
- Block public access setting disabled
- Bucket policy configuration
- Successful webpage load via S3 endpoint
- CloudFront distribution settings
- Successful webpage load via CloudFront domain

---

## Folder Structure

```
cloudbank-aws-hosting/
├── README.md
├── cloudbank.html
└── screenshots/
    ├── 01-s3-bucket-creation.png
    ├── 02-file-upload.png
    ├── 03-static-hosting-enabled.png
    ├── 04-403-error.png
    ├── 05-block-public-access-disabled.png
    ├── 06-bucket-policy.png
    ├── 07-successful-s3-load.png
    ├── 08-cloudfront-distribution.png
    └── 09-successful-cloudfront-load.png
```

---

## Notes

- This project was completed using an AWS Free Tier account
- Route 53 domain configuration was intentionally skipped due to cost
- All resources should be deleted or disabled after the project to avoid unexpected charges

---

## Future Improvements

- Implement CloudFront Origin Access Control (OAC) to keep the S3 bucket fully private and restrict all access through CloudFront only
- Configure a custom domain using Route 53 and attach an SSL certificate through AWS Certificate Manager for HTTPS support
- Add a CloudFront invalidation workflow to automatically clear cached content when the HTML file is updated
