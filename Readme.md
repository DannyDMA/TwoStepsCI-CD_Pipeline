Read.md

# AWS CI/CD PIPELINE
This repository contains AWS CI/CD PIPELINE Creation steps.

PROJECT 
2 Stages Code Pipeline Project Objectives

Setup a two stages CI/CD pipeline using CodePipeline to automatically deploy a static website on amazon S3 bucket.
The website will be a simple HTML webpage displaying your name.
Source your code from your personal Github account.

---

### GitHub Repository
Create a repository in GitHub  and clone it with your Local Repository in Git and Push your Index.html file to your Source Stage (GitHub Repository)

[![GitHub Repository](./images/repo.png)](images/repo.png)

---

### S3 Bucket
Set up your S3 Bucket to host your website.
NOTE. Allow Public Network access into the Bucket

[![Public Network access](./images/access.png)](images/access.png)

Enable Static website Hosting in your bucket

[![Enable Static website Hosting](./images/enabling.png)](images/enabling.png)

Add your bucket policy to give Permission

[![Add your bucket policy](./images/bucketpolicy.png)](images/bucketpolicy.png)

---

### CodePipeline
Create a CodePipeline and add your Source Stage (Github App).

[![CodePipeline](./images/pipeline.png)](images/pipeline.png)

---

### My Website
Website_Preview
[![Website](./images/display.png)](images/display.png)