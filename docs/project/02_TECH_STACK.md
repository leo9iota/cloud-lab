# Recommended Cloud Lab Stack

## TL;DR

- Start with Git, Terraform and the chosen provider's identity and billing tools.
- Introduce configuration management after the first guest can be created and removed safely.
- Use the [architecture](./01_ARCHITECTURE.md) to separate long-lived state from disposable exercises.

---

## Tool Selection

| Tool | Suggested role | When to introduce it |
| :--- | :------------- | :------------------- |
| Git | Version infrastructure definitions and runbooks | Immediately. Review every change before applying it. |
| Terraform | Describe the private network, access policy, VM and storage | First sandbox. Review [provider coverage](https://developer.hashicorp.com/terraform/intro) for each resource. |
| Provider CLI and console | Verify account, region, inventory and costs independently | Before the first plan and after every teardown. |
| PowerShell 7 | Run local checks from Iota | When automating prerequisites or inspecting plans on Windows. |
| `just` and `Justfile` | Standardize operator commands | When a workflow has been tested by hand. Keep apply and teardown explicit. |
| Ansible | Configure packages and users on Linux guests | After provisioning works. Use a [Linux or WSL control node](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html). |
| Docker Compose | Deploy an example application to one VM | For a workload that can be recreated without a cluster. |
| GitHub Actions | Run format and validation checks | Once configuration exists. Review identity scope before granting cloud access. |
| Tailscale | Provide a private path across environments | When the exercise needs cross-network access and both endpoints have an owner. |
| Caddy | Route HTTPS requests to test applications | When learning DNS and certificates. Treat public exposure as a separate decision. |
| Prometheus + Grafana | Investigate application performance | When provider metrics leave a specific question unanswered. Set retention limits. |
| Packer | Produce repeatable base images | When repeated guest setup is slow. Track image and snapshot cleanup costs. |
| Kubernetes / K3s | Study rollout, scheduling and failure recovery | After the single-VM exercise. Estimate the complete cluster cost first. |

## Choosing the First Provider

Compare two candidates with the same workload, region needs, runtime and traffic estimate. Pick a cloud with managed identity and networking features if the goal is platform engineering. A small VM provider is a reasonable alternative for learning Linux operations. Record the reason for the choice before adopting provider-specific modules.

Proxmox belongs in the [Home Lab](https://github.com/leo9iota/home-lab) unless an exercise explicitly calls for rented bare metal. No provider or paid resource is assumed here.

---

[Lab overview](./00_CLOUD_LAB.md) · [Project Hub](../PROJECT.md)
