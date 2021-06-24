The ***pnap*** provider is used to interact with Bare Metal Cloud resources. You can use it to deploy and destroy bare metal machines as well as perform different actions on those servers. 

To install the provider, copy and paste this code into your Terraform configuration. Then, run `terraform init`.

```
terraform {
  required_providers {
    pnap = {
      source = "phoenixnap/pnap"
      version = "0.6.0"
    }
  }
}

provider "pnap" {
  # Your configuration options here
  #
  #
  #
}
```