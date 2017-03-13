# Prerequisites
1. A Windows machine (Sorry, this is running PowerShell!)
2. PowerShell > 5.0
2. Node.js [Install it here](https://nodejs.org/en/)
3. [AWS Powershell Cmdlets](http://docs.aws.amazon.com/powershell/latest/userguide/pstools-getting-set-up.html)
4. [PowerShell-Yaml](https://www.powershellgallery.com/packages/powershell-yaml) `Install-Module -Name powershell-yaml`
5. [Pester](https://github.com/pester/Pester) (comes with PS 5.0 or `Install-Module -Name pester`
6. [PSake](https://github.com/psake/psake) `Install-Module -Name psake`

# Deployment Steps
1. Clone repository
2. Ensure you have credentials set for both the [AWS PowerShell Cmdlets](http://docs.aws.amazon.com/powershell/latest/userguide/specifying-your-aws-credentials.html) **and** [Serverless](https://serverless.com/framework/docs/providers/aws/guide/credentials/)
3. Edit `serverless-ephemera\config.yml` to reflect the bucket names you want (if you're hosting your Ephemera website under a custom domain you'll want this reflected in the `public_bucket_name` as per [this document](http://docs.aws.amazon.com/AmazonS3/latest/dev/website-hosting-custom-domain-walkthrough.html#root-domain-walkthrough-s3-tasks)
4. Open a PowerShell console and CD to the root of the repository.
5. `Invoke-PSake -parameters @{stage='prod'}`
6. Wait!

# Decommission Steps
1. Follow steps 1-4 from the deployment steps
2. `Invoke-PSSake -taskList destroy`