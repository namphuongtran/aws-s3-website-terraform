# AWS S3 website with Terraform

Terraform modules that create an S3 bucket with static website hosting and an AWS resource group, one set per environment.

**Stack:** Terraform 1.2 or later, AWS provider 5.16.2  
**Status:** Old learning project, no longer maintained.

## Modules

| Module | What it creates |
|---|---|
| `modules/resource-group` | A resource group that collects resources by their tags |
| `modules/bucket` | An S3 bucket with a website configuration: `index.html`, `error.html`, and a redirect from `docs/` to `documents/` |

The modules set no public access policy, so the website is not public until you add one.

## Before you run it

- `backend.tf` keeps the state in an S3 bucket and a DynamoDB lock table. Both must exist already: change their names to your own.
- Bucket names are unique across AWS. Change `organization` in `variables.tf`, which is part of the name.
- `application_environments` lists the environments to create. The default is `test`.
- The region is set to `us-east-1` in `providers.tf`.

## Usage

```sh
terraform init
terraform plan
terraform apply
```

`terraform apply` creates resources in your AWS account, which may cost money. Remove them with `terraform destroy`.
