# Tag Compliance Report

## Summary
- **Total Resources Evaluated:** 18
- **Tagged Resources (Compliant):** 8
- **Non-Compliant Resources:** 10
- **Compliance Rate:** 44%
- **Date:** 2026-03-23
- **Config Rule:** required-tags
- **Required Tags:** Environment, Owner, Project, CostCenter

## Compliant Resources
| Resource Type | Resource ID |
|---------------|-------------|
| AWS::EC2::Instance | i-07ca6da070dd5226c |
| AWS::EC2::VPC | vpc-08e2e436febf06f95 |
| AWS::EC2::VPC | vpc-0b1948e6cda587154 |
| AWS::S3::Bucket | ce-bootcamp-tfstate-rizwan66 |
| AWS::S3::Bucket | ce-lab-archive-930387 |
| AWS::S3::Bucket | ce-lab-data-930387 |
| AWS::S3::Bucket | ce-lab-logs-930387 |
| AWS::S3::Bucket | cicd-best-practices-artifacts-ea06657a |

## Non-Compliant Resources
| Resource Type | Resource ID | Missing Tags |
|---------------|-------------|--------------|
| AWS::EC2::InternetGateway | igw-040f11dede408e381 | Environment, Owner, Project, CostCenter |
| AWS::EC2::InternetGateway | igw-0a8c8ce9f42ab1ac4 | Environment, Owner, Project, CostCenter |
| AWS::EC2::NetworkAcl | acl-01f82a2532a4562d9 | Environment, Owner, Project, CostCenter |
| AWS::EC2::NetworkAcl | acl-0fb30c1a05388fb55 | Environment, Owner, Project, CostCenter |
| AWS::EC2::NetworkInterface | eni-05f63711dab2aabbb | Environment, Owner, Project, CostCenter |
| AWS::EC2::RouteTable | rtb-0ab0ec36d71c0ed0a | Environment, Owner, Project, CostCenter |
| AWS::EC2::RouteTable | rtb-0ccf20ce673ab0465 | Environment, Owner, Project, CostCenter |
| AWS::EC2::RouteTable | rtb-0ed18db3066fec96b | Environment, Owner, Project, CostCenter |
| AWS::EC2::SecurityGroup | sg-024fbe844ee7f311e | Environment, Owner, Project, CostCenter |
| AWS::EC2::Subnet | subnet-01272f1a33992258c | Environment, Owner, Project, CostCenter |

## Remediation Plan
1. Tag remaining VPC infrastructure resources (Internet Gateways, Network ACLs, Route Tables, Security Groups, Subnets) by 2026-03-30
2. Enable tag policies in AWS Organizations to enforce tagging at resource creation
3. Implement IaC tagging defaults in Terraform using default_tags
4. Set up AWS Service Control Policies to deny resource creation without required tags

## Tagged Resources Evidence
All tagged resources have the following tags applied:
- **Environment:** development
- **Owner:** rizwan
- **Project:** bootcamp
- **CostCenter:** training

## Screenshots
- costs-by-environment.png (available after 24 hours - tags activated 2026-03-23)
- costs-by-owner.png (available after 24 hours - tags activated 2026-03-23)
- config-compliance.png