## Prerequisites:
* [Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html)
* [Create Access Key and Secret Key](https://aws.amazon.com/premiumsupport/knowledge-center/create-access-key/)
* [Install Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli)
* [Create an account in Cloud Central](https://cloud.netapp.com/)

**1.** Create a new directory and upload the files "**main.tf**", "**terraform.tf**" and "**terraform.tfvars**"  <br />

### Terraform Files <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformUploadFiles.PNG?raw=true" alt="Files"/>
</p>

**2.** Download the CVO AWS policy with: `wget 'https://occm-sample-policies.s3.amazonaws.com/Policy_for_Cloud_Manager_3.8.7.json' -O CloudManagerPolicy.json` <br />

### AWS JSON Policy <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/WGETCloudManagerPolicy.PNG?raw=true" alt="Files"/>
</p>

**3.** Generate and copy an authentication Token from this link [Refresh-Token](https://services.cloud.netapp.com/refresh-token/).  <br />

### Cloud Central Token <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/RefreshTokenGenerator.png?raw=true" alt="Token"/>
</p>

**4.** Configure the AWS Access key, Secret key, region and file out format using the command `aws configure`.  <br />

### AWS configuration <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformAWSConfigure.PNG?raw=true" alt="AWS configuration"/>
</p>

**5.** Enter the AWS region, VPC-ID, Subnet-ID and Token from Cloud Central in the **"terraform.tfvars"**.  <br />

### Variables in terraform.tfvars <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformVariableFile1.PNG?raw=true" alt="Variables"/>
</p>


**6.** Initialize the terraform providers using `terraform init` command.  <br />

### Terraform init <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformInit.png?raw=true" alt="terraform init"/>
</p>

**7.** Check that the providers (**"AWS and NetApp Cloud Manager"**) were initialized successfully.  <br />

### Terraform init <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformInit1.png?raw=true" alt="Terraform init"/>
</p>

**8.** Run `terraform plan` command.  <br />

### Terraform plan <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformPlan.png?raw=true" alt="Terraform plan"/>
</p>

**9.** Run `terraform apply` command.  <br />

### Terraform apply <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformApply.png?raw=true" alt=""/>
</p>

**10.** Enter **YES** to accept the deployment.  <br />

### Terraform apply <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformApply1.png?raw=true" alt=""/>
</p>

**11.** Wait until the deployment is finished, it usually takes 5-6mins. If this takes longer its likely to do with networking connectivity. Make sure that the subnet where the Cloud Connector is being deployed has internet outbound connectivity - check this [Link](https://docs.netapp.com/us-en/occm/reference_networking_cloud_manager.html#endpoints-to-manage-resources-in-aws) for further details. if the deployment fails due to networking issues you would need to delete the VM manually and then run `terraform destroy` command as it is explain in [Page number 2](https://github.com/jorgeedugona/CVOTerraForm/wiki/Destroying-Cloud-Manager-Connector).  <br />

### Deployment completed <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformApply2.png?raw=true" alt=""/>
</p>
