## Naming and tagging

## What I created
I created `rg-quotequex-dev-cac-001`, the first Azure resource group for this project,
in CanadaCentral region.

## Naming pattern
New resources follow `<type>-<project>-<env>-<region>-<instance>`,

Storage account names allow only lowercase letters and numbers,
so they drop the hyphens: `stquotequexdevcac001`.


## Required tags
| Tag | Value | Purpose |
|---|---|---|
| `env` | `dev` | Identifies the environment |
| `owner` | `Abdou` | Shows who is responsible |
| `project` | `quotequex` | Groups costs by project |

## Policy enforcement
I assigned the built-in Azure Policy **Require a tag on resources**
to the `rg-quotequex-dev-cac-001` resource group, once for each required tag.
It denies the creation of resources that are missing a required tag.

## Testing
I tried to create a storage account without tags. Validation failed,
which confirms the policy is working.

![Storage account blocked by policy](QuoteQuex/docs/images/policy-denial.PNG)
