
# Tag Compliance Report

## Summary

Total Resources:

50

Tagged Resources:

10

Compliance Rate:

20%

---

# Required Tags

All resources should contain:

| Tag         | Purpose                      |
| ----------- | ---------------------------- |
| Environment | Deployment environment       |
| Owner       | Responsible team             |
| Project     | Application/project tracking |
| CostCenter  | Financial allocation         |

---

# Non-Compliant Resources

Example:

| Resource ID    | Missing Tags |
| -------------- | ------------ |
| i-0123456789   | Owner        |
| bucket-example | CostCenter   |

---

# Remediation Plan

## 1. Tag Remaining Resources

Complete tagging of all AWS resources.

Target Date:

30 September 2026

## 2. Enable AWS Organizations Tag Policies

Implement centralized tag governance.

## 3. Implement IaC Tag Defaults

Add mandatory tags in:

- CloudFormation
- Terraform

---

# Evidence Screenshots

1. Cost Explorer by Environment: costs-by-environment.png
2. Cost Explorer by Owner: costs-by-owner.png
3. AWS Config Compliance: config-compliance.png
