# Cloud Lab Roadmap

## TL;DR

- Start with a cost estimate and a teardown plan. This exercise requires no cloud resources.
- The first deployment should be small enough to remove and rebuild in one session.
- These are proposed exercises. Use the [Specs Hub](../SPECS.md) for approved work.

---

## Suggested Exercises

| Order | Exercise | Evidence of completion |
| :---- | :------- | :--------------------- |
| 1 | Compare two providers for one Linux VM, a small disk and private administrative access. | Record the region, currency, pricing date, expected runtime, idle charges and cleanup deadline. |
| 2 | Establish a sandbox identity, MFA, billing notifications and a spending limit chosen by the operator. | Confirm who receives alerts and which account and region the operator can change. |
| 3 | Plan a network and guest with Terraform. Choose a state backend and document recovery. | Review the plan for resource count, network exposure, estimated cost and resources retained after teardown. |
| 4 | After separate deployment approval, provision the guest, connect privately and remove the exercise. | Verify the intended access path, check the provider inventory for leftovers and reconcile charges later. |
| 5 | Rebuild the guest and use Ansible and Compose to serve a private test page. | A second configuration run makes no unintended changes. A fresh guest serves the same content. |
| 6 | Add automated checks and a recovery drill. | A deliberately invalid change fails validation. The operator restores a test dataset and documents elapsed time. |

## First Cost Worksheet

Estimate the planned run and a forgotten weekend separately. Include the price of each attached disk, network component and retained snapshot. For each item record the provider's billing unit and minimum charge. Keep a link to the provider's pricing page and note the date checked.

If the estimated worst case exceeds the operator's limit, reduce the exercise before deployment. Set an independent reminder to check for billable leftovers.

## Later Experiments

Try an image build with Packer, compare it with a configured base image and remove unused copies. Explore K3s using a time-limited environment after measuring the single-VM baseline. For a hybrid experiment, connect one disposable guest in each lab and verify that household services remain unreachable.

---

[Lab overview](./00_CLOUD_LAB.md) · [Project Hub](../PROJECT.md)
