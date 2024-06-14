Read.md

# AWS CI/CD PIPELINE
This repository contains AWS CI/CD PIPELINE Creation steps.

PROJECT 
[![Project](./images/project.png)](images/project.png)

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

### Deployed Template (Importer)
Deployed template in us-west-2 region to allocate an Elastic IP Address using resources, Reference all available variables from SampleNetworkCrossStack, Create a Mapping function to dynamically choose regions, Create Parameters for requesting user inputs as much as possible, Output the value of the Private IPV4 Address and DNS name of the EC2 instance

[![Deplyed Template](./images/MyTemplate1.png)](images/MyTemplate1.png)
[![Template CONT](./images/MyTEMPLATE2.png)](images/MyTEMPLATE2.png)
[![Running Stack of Template](./images/ImportStack.png)](images/ImportStack.png)

---

### CodePipeline
Create a CodePipeline and add your Source Stage (Github App).

[![CodePipeline](./images/pipeline.png)](images/pipeline.png)

---

### My Website
Website_Preview
[![Website](./images/display.png)](images/display.png)