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