# Cloud Lab Architecture

## TL;DR

- Begin with one sandbox, one region and one short-lived Linux guest.
- Keep identity, spending controls and Terraform state outside the disposable workload.
- Plan how to reach, inspect and remove the guest before provisioning it.

---

## Proposed Boundaries

| Layer | Lifetime | Responsibility |
| :---- | :------- | :------------- |
| Account or project | Across exercises | Restrict access, require MFA for human administrators and assign a billing contact. |
| State storage | Across exercises | Preserve the resource mapping, protect access and retain a recoverable previous version. |
| Sandbox network | One exercise unless intentionally shared | Define a private subnet, required outbound paths and narrowly scoped inbound rules. |
| Workload | Until the stated expiry | Run one small Linux VM with a test service and identifiable test data. |
| Evidence | After cleanup | Retain sanitized cost estimates, verification results and lessons learned. |

Use a provider-managed session mechanism or another explicitly chosen private route for the first connection. Before adding a gateway, public address or private endpoint, estimate its cost and check whether the exercise needs it. Leave home network routing out of the first sandbox.

## Terraform State

Use separate state for independently disposable environments. Avoid placing state storage inside the deployment that will be destroyed. Choose a backend with restricted access, encryption, recovery and [state locking](https://developer.hashicorp.com/terraform/language/state/locking). Verify the specific backend supports locking.

Keep credentials, state files and saved plans out of Git. Review [Terraform's sensitive data guidance](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) before choosing a backend or sharing plan output. If state becomes unavailable, pause changes and reconcile actual resources against a recovered copy before retrying.

## Cost & Teardown

Document who owns the exercise, when it expires, the estimated hourly total and an idle cost estimate. Include storage, public addresses, gateways, logging and traffic. A budget notification can arrive after usage, as described in [AWS Budgets guidance](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html). Set a cleanup deadline independently of alerts.

Review the removal plan for shared resources. After removal, inspect the provider inventory for disks, snapshots, addresses and gateways. Recheck costs after billing data catches up. Record intentional exceptions with an owner and review date.

---

[Lab overview](./00_CLOUD_LAB.md) · [Project Hub](../PROJECT.md)
