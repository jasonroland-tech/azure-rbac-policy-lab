# Azure RBAC, Custom Roles and Policy Guardrails

> **Loom walkthrough (8 min):** _link coming soon_

**Lab 8 of the Lakeview Health identity series.**

**The problem:** Lakeview Health handed out broad Azure roles at the subscription level. A junior developer who only needed to look at production could change it, on call staff who only needed to restart servers could delete them, and nothing stopped anyone, even an admin, from building an oversized VM in dev and forgetting it.

**What I built:** three layers of control. **RBAC** gives the smallest role at the smallest scope. A **custom role** grants exactly what on call staff need. An **Azure Policy** guardrail blocks oversized VMs no matter who asks.

**Outcome:** Jordan can see prod but can't change it. The VM Operator role can restart a VM but is denied deleting it. A large VM in dev is refused even for an Owner, with a message telling people what to do instead.

| | |
| --- | --- |
| **Tools** | Azure RBAC, custom role definitions, Azure Policy, resource groups and tags, Microsoft Entra ID |
| **Skills** | Least privilege, role scoping, custom roles, governance guardrails, access verification, keeping policies current |
| **Time** | About 1.5 hours |

---

## Architecture

```mermaid
flowchart TB
    subgraph Sub["Azure subscription"]
        CR["Custom role:<br/>Lakeview VM Operator<br/>read, start, stop, restart"]
        subgraph PROD["rg-lakeview-prod (environment: prod)"]
            P1["Jordan: Reader<br/>(active, permanent)"]
        end
        subgraph DEV["rg-lakeview-dev (environment: dev)"]
            POL["Policy: allowed VM sizes<br/>small B-series only"]
            VM["test VM"]
        end
    end
    CR -. "assigned to Jordan on dev for the test" .-> VM
```

| Layer | Answers | Setting |
| --- | --- | --- |
| RBAC role assignment | Who can do what, where | Jordan Lee (Junior Developer): Reader on `rg-lakeview-prod`, nothing else |
| Custom role | What a job actually needs | [Lakeview VM Operator](roles/lakeview-vm-operator.json), assignable at the subscription |
| Azure Policy | What anyone may build | Only small B-series sizes (`Standard_B1s`, `Standard_B2s`, `Standard_B2ats_v2`) in `rg-lakeview-dev` |

Full access design: [RBAC matrix](docs/rbac-matrix.md).

---

## Prerequisites

| Need | Details |
| --- | --- |
| Azure subscription | With **Owner** or **User Access Administrator** so you can assign roles |
| Test user | Jordan Lee, a normal Entra user with no Azure roles |
| Resource groups | `rg-lakeview-dev` and `rg-lakeview-prod` |
| Region | One where your VM sizes are offered. North Central US needed `Standard_B2ats_v2` |
| Note | If PIM is active in the tenant, set new assignments to **Active** and **Permanent** on purpose, since the portal defaults to Eligible |

## Naming conventions

| Item | Pattern | Example |
| --- | --- | --- |
| Resource groups | `rg-<company>-<environment>` | `rg-lakeview-prod` |
| Custom roles | `<Company> <Job>` | `Lakeview VM Operator` |
| Policy assignments | `<Rule> - <environment>` | `Allowed VM sizes - dev` |
| Tags | `environment` on every resource group | `environment: dev` |

---

## How it works

### 1. Give Jordan the smallest role at the smallest scope
Reader on `rg-lakeview-prod` only, **active and permanent**. A read only role doesn't need just in time access. (The portal defaulted to *eligible*; see lessons learned.)

<img src="screenshots/01-jordan-reader-active.png" width="850" alt="Check access: Jordan has Reader on rg-lakeview-prod">

### 2. Verify it from Jordan's side
Signed in as Jordan, the only resource group he can see is `rg-lakeview-prod`.

<img src="screenshots/01b-jordan-sees-prod-only.png" width="850" alt="Jordan's resource group list shows only rg-lakeview-prod">

### 3. Prove read only means read only
Adding a tag is the safest possible write. Azure refused it: **AuthorizationFailed** on `Microsoft.Resources/tags/write`.

<img src="screenshots/02-jordan-authorization-failed.png" width="850" alt="Error details: authorization failed for tags/write">

<img src="screenshots/02a-jordan-tag-denied.png" width="850" alt="Tag save failed in the portal">

### 4. Write a custom role for on call staff
Built in Virtual Machine Contributor can also create and delete VMs. **Lakeview VM Operator** has only 7 actions: read the VM and its status, start, restart, power off and deallocate. No write, no delete.

The heart of [`roles/lakeview-vm-operator.json`](roles/lakeview-vm-operator.json): it can start, stop and restart, but has no `write` or `delete` action.

```json
"Actions": [
  "Microsoft.Compute/virtualMachines/read",
  "Microsoft.Compute/virtualMachines/instanceView/read",
  "Microsoft.Compute/virtualMachines/start/action",
  "Microsoft.Compute/virtualMachines/restart/action",
  "Microsoft.Compute/virtualMachines/powerOff/action",
  "Microsoft.Compute/virtualMachines/deallocate/action",
  "Microsoft.Resources/subscriptions/resourceGroups/read"
]
```

<img src="screenshots/03-custom-role-created.png" width="850" alt="Lakeview VM Operator listed as a custom role">

<img src="screenshots/03b-custom-role-permissions.png" width="850" alt="Custom role permissions: read and power operations only">

### 5. Test the custom role both ways
With the role on dev, Jordan **restarted** a test VM successfully, then tried to **delete** it and was denied on `Microsoft.Compute/virtualMachines/delete`.

<img src="screenshots/06-jordan-restart-succeeded.png" width="850" alt="Restart succeeded as Jordan">

<img src="screenshots/07-jordan-delete-denied.png" width="850" alt="Delete denied for Jordan">

### 6. Add a guardrail that applies to everyone
Assigned **Allowed virtual machine size SKUs** to `rg-lakeview-dev` with a custom non compliance message, then tried to build a `Standard_D2as_v5` as an Owner. It was refused with **RequestDisallowedByPolicy** and the message.

<img src="screenshots/04-policy-assignment.png" width="850" alt="Policy assignment: Allowed VM sizes - dev">

<img src="screenshots/05-vm-size-denied-by-policy.png" width="850" alt="VM creation denied by policy with the custom message">

### 7. Keep the guardrail current
B1s and B2s were retiring and unavailable in the region, so the policy was blocking every VM. I added the newer `Standard_B2ats_v2` and updated the message.

[`policy/allowed-vm-sizes.parameters.json`](policy/allowed-vm-sizes.parameters.json):

```json
{
  "listOfAllowedSKUs": {
    "value": ["Standard_B1s", "Standard_B2s", "Standard_B2ats_v2"]
  }
}
```

<img src="screenshots/04b-policy-updated-sizes.png" width="850" alt="Policy parameters updated with Standard_B2ats_v2">

---

## Results

| Test | Expected | Result |
| --- | --- | --- |
| Reader assignment | Active, permanent, this resource group only | ✅ |
| Jordan's view | Sees `rg-lakeview-prod` and no other resource group | ✅ |
| Write to prod | AuthorizationFailed on `tags/write` | ✅ |
| Custom role | 7 actions, read and power only | ✅ |
| Custom role, allowed | Restart succeeds | ✅ |
| Custom role, denied | Delete fails on `virtualMachines/delete` | ✅ |
| Policy | Oversized VM in dev denied, even for an Owner | ✅ |
| Policy upkeep | Allowed list updated when sizes retired | ✅ |

---

## Verification checklist

- [x] Jordan has Reader on `rg-lakeview-prod` only, Active and permanent
- [x] Jordan can see prod but a tag write fails with AuthorizationFailed
- [x] Custom role `Lakeview VM Operator` created with 7 actions
- [x] Custom role tested both ways: restart allowed, delete denied
- [x] Allowed VM sizes policy assigned to `rg-lakeview-dev`
- [x] A disallowed size is refused with RequestDisallowedByPolicy, even for an Owner
- [x] Policy parameters kept current with sizes the Region offers

---

## Troubleshooting and lessons learned

- **Check the assignment type every time.** With PIM available, the portal made the Reader assignment *Eligible, time bound* by default. Jordan saw "Don't have a subscription?" until it was changed to *Active, permanent*. Read only roles can be standing access; roles that change things should be eligible ([Lab 9](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab)).
- **Test denial with the safest possible write.** A tag write proves Reader is read only without risking anything if the test were wrong.
- **RBAC and Policy are different layers.** RBAC stops the wrong person. Policy stops the wrong thing, even when the right person asks for it.
- **Guardrails need upkeep.** A policy that only allows retired sizes blocks everything.
- **New policies take time.** The assignment took several minutes before it denied requests.

---

## Cleanup

Keep both resource groups for [Lab 9](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab). Remove the rest:

1. Delete any test VMs (VMs cost money even when idle, unless deallocated).
2. Remove Jordan's custom role assignment, then delete `Lakeview VM Operator` (a role can't be deleted while assigned).
3. Remove the policy assignment if you're done testing.
4. When the series is over: `az group delete --name rg-lakeview-dev` and the same for prod.

## What I'd do in production

- **Assign roles to groups, not people,** and make write roles eligible through PIM.
- **Manage roles and policies as code** (Bicep or Terraform) so changes are reviewed.
- **Use policy initiatives** for required tags, allowed regions and allowed SKUs together, with a compliance dashboard.
- **Review custom roles regularly** so actions don't creep in over time.

Rebuild it yourself: [LAB-GUIDE.md](LAB-GUIDE.md).

---

## Lakeview Health identity lab series

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | **azure-rbac-policy-lab** (this repo) | Azure RBAC, custom roles and Policy |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Okta identity audit with Python |
| 11 | [entra-workload-identities-lab](https://github.com/jasonroland-tech/entra-workload-identities-lab) | App registrations, managed identity and consent |
| 12 | [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid SSO with Okta SAML (real work) |

All names and data are fictional; subscription and tenant details are redacted.
