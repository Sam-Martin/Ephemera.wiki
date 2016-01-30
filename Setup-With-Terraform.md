## Setup
Ensure you have the AWS PowerShell cmdlets [installed and configured](http://docs.aws.amazon.com/powershell/latest/userguide/pstools-getting-started.html).  

##### 1) Install Terraform
Install Terraform from https://terraform.io/intro/getting-started/install.html

##### 2) Create a KMS encryption key
As per the [AWS Getting Started Guide](http://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html).  
This is used to encrypt the API key we'll be using to sign the S3 upload URLs

##### 3) Clone & Configure the Ephemera Repository
1. `git clone https://github.com/Sam-Martin/Ephemera.git`
2. Create a new text file as `.\terraform\terraform.tfvars` and populate according to the following
```
access_key = "YOUR_ACCESS_KEY_HERE"
secret_key = "YOUR_SECRET_KEY_HERE"
aws_account_id = "YOUR_AWS_ACCOUNT_ID_HERE"
private_bucket_name = "THE_NAME_OF_THE_BUCKET_WHERE_YOU_WANT_TO_STORE_THE_SECRETS"
public_bucket_name= "THE_NAME_OF_THE_BUCKET_WHERE_YOU_WANT_TO_STORE_THE_WEBSITE"
public_bucket_url = "PUBLIC_URL_OF_THE_BUCKET"
```
![Screenshot](http://i.imgur.com/O8OqC8M.png)  
(You can also add additional parameters here to further customise your setup, see [variables.tf](https://github.com/Sam-Martin/Ephemera/blob/master/terraform/variables.tf) for a full list.)

##### 4) Clone & Compile the AWS API Swagger Importer
1. [Install Maven](https://maven.apache.org/)
2. Ensure you have your AWS default credentials set (`$home\.aws\config`)
2. `cd ..`  
3. `git clone https://github.com/awslabs/aws-apigateway-swagger-importer.git`  
4. `cd .\aws-apigateway-swagger-importer\`  
5. `mvn assembly:assembly`  

#### 5) Execute Install-Ephemera.ps1
Execute `Install-Ephemera.ps1` and pass the variables requested.  
![Screenshot](http://i.imgur.com/ngYlhvn.png)

##### 7) Done!
1. Browse your website bucket's URL and try uploading a secret!  

### Troubleshooting
See [Wiki - Troubleshooting](https://github.com/Sam-Martin/Ephemera/wiki/Troubleshooting) for FAQs, or raise an issue if necessary.