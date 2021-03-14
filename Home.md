# Welcome to how to deploy Cloud Connector using Terraform wiki!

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

**2.** Generate and copy an authentication Token from this link [Refresh-Token](https://services.cloud.netapp.com/refresh-token/).  <br />

### Cloud Central Token <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/RefreshTokenGenerator.png?raw=true" alt="Token"/>
</p>

**3.** Configure the AWS Access key, Secret key, region and file out format using the command `aws configure`.  <br />

### AWS configuration <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformAWSConfigure.PNG?raw=true" alt="AWS configuration"/>
</p>

**4.** Enter the AWS region, VPC-ID, Subnet-ID and Token from Cloud Central in the **"terraform.tfvars"**.  <br />

### Variables in terraform.tfvars <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformVariableFile1.PNG?raw=true" alt="Variables"/>
</p>


**5.** Initialize the terraform providers using `terraform init` command.  <br />

### Terraform init <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformInit.png?raw=true" alt="terraform init"/>
</p>

**6.** Check that the providers (**"AWS and NetApp Cloud Manager"**) were initialized successfully.  <br />

### Terraform init <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformInit1.png?raw=true" alt="Terraform init"/>
</p>

**7.** Run `terraform plan` command  <br />

### Terraform plan <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformPlan.png?raw=true" alt="Terraform plan"/>
</p>

**8.**   .  <br />

###  <br />
<p align="center">
  <img src="?raw=true" alt=""/>
</p>

**9.**   .  <br />


###  <br />
<p align="center">
  <img src="?raw=true" alt=""/>
</p>

**10.**   .  <br />

###  <br />
<p align="center">
  <img src="?raw=true" alt=""/>
</p>

**11.**   .  <br />


###  <br />
<p align="center">
  <img src="?raw=true" alt=""/>
</p>

**12.**   .  <br />


###  <br />
<p align="center">
  <img src="?raw=true" alt=""/>
</p>

**13.**   .  <br />


###  <br />
<p align="center">
  <img src="?raw=true" alt=""/>
</p>

**14.**   .  <br />


###  <br />
<p align="center">
  <img src="?raw=true" alt=""/>
</p>

**15.**   .  <br />

###  <br />
<p align="center">
  <img src="?raw=true" alt=""/>
</p>

**16.**   .  <br />

