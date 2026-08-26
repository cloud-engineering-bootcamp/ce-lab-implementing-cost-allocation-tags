# AWS Cost Allocation Tagging Strategy

## Purpose

This document defines the tagging strategy used to improve AWS cost visibility, resource ownership tracking, and financial accountability.

# Required Tags

## 1. Environment

Purpose:
Identifies the deployment environment.

Allowed Values:

- production
- staging
- development

Example:

Environment = development


---

## 2. Owner

Purpose:
Identifies the responsible team or individual.

Allowed Values:

- platform-team
- security-team
- application-team

Example:

Owner = platform-team


---

## 3. Project

Purpose:
Tracks AWS costs by project.

Example:

Project = bootcamp


---

## 4. CostCenter

Purpose:
Maps AWS spending to finance department codes.

Example:

CostCenter = training


---

# Tag Naming Convention

## Keys

Use PascalCase:


Environment

Owner

Project

CostCenter


## Values

Use lowercase with hyphens:

Examples:

web-application

platform-team

development

cost-001

---

# Tag Enforcement

Tags will be enforced through:

1. AWS Config required-tags rule
2. AWS Organizations tag policies
3. Infrastructure as Code templates


---

# Ownership Model

| Tag         | Owner            |
| ----------- | ---------------- |
| Environment | Cloud Team       |
| Owner       | Application Team |
| Project     | Project Manager  |
| CostCenter  | Finance Team     |

<pre class="overflow-visible! px-0!" data-start="1265" data-end="1429"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"></pre></div></div></div></div></div></div></div></div></div></div></div></div></div></pre>
