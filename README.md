# Terraform-Module-VPC-Structure

A reusable Terraform module for creating and managing an AWS VPC.

This module creates an AWS VPC with configurable CIDR blocks, enabled DNS support, enabled DNS hostnames, and customizable tags.

## Features

* Creates an AWS VPC
* Configurable CIDR block
* Enables DNS support
* Enables DNS hostnames
* Supports custom tags
* Supports versioned module releases

## Usage

```hcl
module "vpc" {
  source = "git::?ref=v1.0.0"https://github.com/jirapurerutika-11/Terraform-Module-VPC-Structure.git

  cidr_block = "10.0.0.0/16"
  vpc_name   = "myapp-dev-vpc"

  tags = {
    Environment = "dev"
    ManagedBy   = "Terraform"
  }
}
```

## Inputs

| Name         | Description                                | Type          | Default | Required |
| ------------ | ------------------------------------------ | ------------- | ------- | -------- |
| `cidr_block` | CIDR block for the VPC                     | `string`      | —       | Yes      |
| `vpc_name`   | Name tag for the VPC                       | `string`      | —       | Yes      |
| `tags`       | Map of additional tags to apply to the VPC | `map(string)` | `{}`    | No       |

## Outputs

| Name     | Description               |
| -------- | ------------------------- |
| `vpc_id` | The ID of the created VPC |

## Resource Created

| Resource       | Description         |
| -------------- | ------------------- |
| `aws_vpc.this` | Creates the AWS VPC |

## Versioning

This module uses Git tags for versioning.

Example:

```text
v1.0.0
```

To use a specific version of this module:

```hcl
source = "git::https://github.com/jirapurerutika-11/Terraform-Module-VPC-Structure.git?ref=v1.0.0"
```
