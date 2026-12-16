KubeRocketCI template for an AWS Terraform root module.

It declares the AWS provider and region, the deployer role and permission boundary inputs, and a demo `random_integer`. Replace the demo resource with your infrastructure.

Terraform 1.5.7 is required: it is the last MPL-2.0 release and the version the KubeRocketCI platform toolchain is standardized on. CI runs `terraform fmt -check`, `init -backend=false` and `validate`.
