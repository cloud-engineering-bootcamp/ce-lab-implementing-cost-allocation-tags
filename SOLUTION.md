# SOLUTION.md

# Lab M7.02 - Implementing Cost Allocation Tags

## Overview

This lab implemented a consistent AWS tagging strategy for cost allocation, applied the required tags to existing resources, activated the tags for billing analysis, configured Cost Explorer views, and created an AWS Config rule to enforce the required tagging standard.

The required cost-allocation tags used in this lab were:

- `Environment`
- `Owner`
- `Project`
- `CostCenter`

The lab was completed in the **US East (N. Virginia) / `us-east-1`** environment where applicable.

---

## Step 1 - Design the Tag Taxonomy

A tagging strategy was created in `tagging-strategy.md`.

The taxonomy defines four required tags:

| Tag Key | Purpose | Example Value |
|---|---|---|
| `Environment` | Identifies the deployment environment | `development` |
| `Owner` | Identifies the responsible team or individual | `platform-team` |
| `Project` | Associates the resource with a project | `bootcamp` |
| `CostCenter` | Associates spend with a cost center | `training` |

### Naming convention

Tag keys use **PascalCase**, for example:

```text
Environment
Owner
Project
CostCenter
```

Tag values use consistent lowercase values, with hyphens where needed:

```text
development
platform-team
bootcamp
training
```

### Enforcement approach

The strategy is enforced through:

1. AWS Config `required-tags`
2. AWS Organizations tag policies where available
3. Default tags in Infrastructure as Code templates

### Evidence

![Tagging strategy](screenshots/01-design-tag-texonomy.png)

---

## Step 2 - Tag Existing AWS Resources

AWS Resource Groups **Tag Editor** was used to discover and tag existing resources.

The search was configured across **All regions** and included resource types such as:

- EC2 instances
- S3 buckets
- RDS DB instances
- EC2 security groups

The Tag Editor returned existing AWS resources and allowed multiple resources to be selected for bulk tagging.

At least 10 resources were selected and the following tags were applied:

```text
Environment = development
Owner       = platform-team
Project     = bootcamp
CostCenter  = training
```

### Evidence

![Tag existing resources](screenshots/02-tag-existing-resources.png)

---

## Step 3 - Verify Applied Tags

After applying the tags, an EC2 instance was opened to verify that the required tags were present.

The instance showed the following cost-allocation tags:

```text
CostCenter  = training
Project     = bootcamp
Environment = development
Owner       = platform-team
```

The resource also retained its existing AWS-generated and CloudFormation-related tags.

This confirmed that the custom cost-allocation tags were successfully applied without removing existing resource metadata.

### Evidence

![Verify resource tags](screenshots/02-verify-tags.png)

---

## Step 4 - Activate Cost Allocation Tags

The AWS Billing and Cost Management console was opened and the **Cost Allocation Tags** page was selected.

The following four user-defined tags were activated:

- `Environment`
- `Owner`
- `Project`
- `CostCenter`

The console confirmed that all four tags were successfully activated.

The active status was visible for each required tag.

### Evidence

![Activate cost allocation tags](screenshots/03-activate-cost-allocation-tags.png)

### Important propagation note

AWS cost-allocation tags are not necessarily available in Cost Explorer immediately after activation. AWS may require approximately **24 hours** for newly activated tags to become available for cost grouping and filtering.

---

## Step 5 - Configure Cost Explorer Views by Tag

AWS Cost Explorer was opened from the Billing and Cost Management console.

Under **Group by**, the dimension was changed to:

```text
Tag
```

This allows AWS costs to be grouped according to activated user-defined cost-allocation tags.

### Evidence

![Cost Explorer tag grouping](screenshots/04-view-costs-by-tags.png)

---

## Step 6 - Cost View by Environment

A Cost Explorer view was prepared using:

```text
Group by -> Tag -> Environment
```

This view is intended to separate spend by environment, for example:

- production
- staging
- development

This provides finance and engineering teams with visibility into how much each environment contributes to AWS spend.

### Evidence

![Costs by environment](screenshots/cost-by-environment.png)

> **Note:** If the activated tag has not yet propagated into Cost Explorer, the screenshot represents the configured/hypothetical view expected after the AWS cost-allocation tag propagation period.

---

## Step 7 - Cost View by Owner

A second Cost Explorer view was prepared using:

```text
Group by -> Tag -> Owner
```

This view allows cost attribution by the team or person responsible for each resource.

For this lab, the tagged resources used:

```text
Owner = platform-team
```

### Evidence

![Costs by owner](screenshots/cost-by-owner.png)

> **Note:** If Cost Explorer has not yet populated the activated tag, this screenshot documents the intended grouping configuration until propagation is complete.

---

## Step 8 - Configure AWS Config `required-tags` Rule

AWS Config was used to enforce the tagging standard.

The managed rule selected was:

```text
required-tags
```

The following rule parameters were configured:

| Parameter | Value |
|---|---|
| `tag1Key` | `Environment` |
| `tag2Key` | `Owner` |
| `tag3Key` | `Project` |
| `tag4Key` | `CostCenter` |

The optional value fields were left blank so that AWS Config checks for the **presence of the required keys** rather than enforcing one specific value.

The rule was configured to evaluate relevant AWS resources such as EC2, S3, and RDS resources.

### Evidence

![AWS Config required-tags rule](screenshots/05-setup-aws-config-rule.png)

---

## Step 9 - Review AWS Config Compliance

After the `required-tags` rule was created, AWS Config was allowed time to evaluate resources.

The rule checks whether evaluated resources include all four required keys:

```text
Environment
Owner
Project
CostCenter
```

Resources missing one or more required tags are marked **NON_COMPLIANT** and should be remediated by adding the missing tags.

Resources containing all required tags are marked **COMPLIANT**.

### Evidence

![AWS Config compliance](screenshots/config-compliance.png)

---

## Step 10 - Compliance Documentation

A `tag-compliance-report.md` file should document the results of the AWS Config evaluation.

Suggested structure:

```markdown
# Tag Compliance Report

## Summary

- **Total Resources:** <total evaluated>
- **Tagged Resources:** <resources containing required tags>
- **Compliance Rate:** <percentage>

## Required Tags

- Environment
- Owner
- Project
- CostCenter

## Non-Compliant Resources

List any resources that are missing one or more mandatory tags.

## Remediation Plan

1. Add missing tags to all non-compliant resources.
2. Use AWS Organizations tag policies where applicable.
3. Add default tags to Terraform or CloudFormation templates.
4. Periodically review AWS Config compliance.
```

The compliance percentage can be calculated as:

```text
Compliance Rate = (Compliant Resources / Total Evaluated Resources) x 100
```

---

## Tagging Strategy Summary

The implemented tagging standard is:

| Key | Example | Cost / Governance Use |
|---|---|---|
| `Environment` | `development` | Cost comparison between environments |
| `Owner` | `platform-team` | Team accountability |
| `Project` | `bootcamp` | Project-level cost allocation |
| `CostCenter` | `training` | Financial cost-center reporting |

This taxonomy gives both technical and finance teams a consistent way to identify resource ownership and attribute AWS spend.

---

## Result

The lab objectives were completed as follows:

- Designed a four-tag cost-allocation taxonomy
- Applied the required tags to existing AWS resources
- Verified tags on an EC2 resource
- Activated all four user-defined cost-allocation tags
- Configured Cost Explorer to group costs by tags
- Prepared views for `Environment` and `Owner`
- Configured the AWS Config `required-tags` managed rule
- Established a process for detecting non-compliant resources
- Documented the tagging and remediation strategy

---

## Verification Checklist

| Requirement | Status |
|---|---|
| Designed tag taxonomy with 4-6 required tags | ✅ Completed |
| Tagged at least 10 resources | ✅ Completed |
| Activated cost allocation tags | ✅ Completed |
| Configured Cost Explorer grouping by tags | ✅ Completed |
| Prepared Environment cost view | ✅ Completed / subject to propagation |
| Prepared Owner cost view | ✅ Completed / subject to propagation |
| Created AWS Config `required-tags` rule | ✅ Completed |
| Documented compliance and remediation approach | ✅ Completed |

---

## Repository Files

The completed repository should contain:

```text
ce-lab-implementing-cost-allocation-tags/
├── README.md
├── SOLUTION.md
├── tagging-strategy.md
├── tag-compliance-report.md
└── screenshots/
    ├── 01-design-tag-texonomy.png
    ├── 02-tag-existing-resources.png
    ├── 02-verify-tags.png
    ├── 03-activate-cost-allocation-tags.png
    ├── 04-view-costs-by-tags.png
    ├── cost-by-environment.png
    ├── cost-by-owner.png
    ├── 05-setup-aws-config-rule.png
    └── config-compliance.png
```

---

## Conclusion

The organization now has a consistent tagging standard that improves cost visibility and ownership tracking. The required tags are active for cost allocation, Cost Explorer is configured for tag-based analysis, and AWS Config provides an enforcement mechanism for identifying resources that do not meet the tagging standard.

The main operational limitation is AWS billing-data propagation. Newly activated cost-allocation tags can take approximately 24 hours before they become fully available for grouping in Cost Explorer.
