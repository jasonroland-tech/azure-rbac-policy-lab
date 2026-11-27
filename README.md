# Azure RBAC, Custom Role and Policy Lab

> **Loom walkthrough:** _link coming soon_

Part of the Lakeview Health series. I controlled who can do what in Azure, and what anyone is allowed to build: a least privilege role assignment scoped to one resource group, a custom role that can operate VMs but never create or delete them, and a policy guardrail that blocks oversized VMs even for an Owner.

## What this proves

| Skill | Evidence |
| --- | --- |
| Least privilege RBAC | Reader scoped to `rg-lakeview-prod` only, active and permanent, verified with Check access, the user's own view and a failed write |
| PIM awareness | Caught the portal defaulting the assignment to Eligible and corrected it to Active for a read only role |
| Custom roles | [`roles/lakeview-vm-operator.json`](roles/lakeview-vm-operator.json): read, start, stop, restart, deallocate; no write or delete |
| Policy guardrails | Allowed VM size SKUs on `rg-lakeview-dev` with a custom non compliance message ([`policy/`](policy)) |
| Tagging | Resource groups tagged `environment: dev` / `prod` for cost and ownership reporting |
| Documentation | [RBAC matrix](docs/rbac-matrix.md) |

## Design

| Layer | Answers | Setting |
| --- | --- | --- |
| RBAC role assignment | Who can do what, where | Jordan Lee (Junior Developer): Reader on `rg-lakeview-prod`, nothing else |
| Custom role | What a job actually needs | Lakeview VM Operator, assignable at the subscription |
| Azure Policy | What anyone may build | Only `Standard_B1s` and `Standard_B2s` in `rg-lakeview-dev` |

## Results

| Test | Expected | Result |
| --- | --- | --- |
| Reader assignment | Active, permanent, this resource group only | ✅ [screenshot](screenshots/01-jordan-reader-active.png) |
| Jordan's view | Sees `rg-lakeview-prod` and no other resource group | ✅ [screenshot](screenshots/01b-jordan-sees-prod-only.png) |
| Jordan writes to prod (adds a tag) | AuthorizationFailed on `Microsoft.Resources/tags/write` | ✅ [details](screenshots/02-jordan-authorization-failed.png), [portal](screenshots/02a-jordan-tag-denied.png) |
| Custom role created | Lakeview VM Operator listed as CustomRole | ✅ [screenshot](screenshots/03-custom-role-created.png) |
| Custom role permissions | 7 actions: read and power operations only | ✅ [screenshot](screenshots/03b-custom-role-permissions.png) |
| Policy assigned | Allowed VM sizes on `rg-lakeview-dev` | ✅ [screenshot](screenshots/04-policy-assignment.png) |
| Standard_D2as_v5 VM in dev | RequestDisallowedByPolicy with the custom message | ✅ [screenshot](screenshots/05-vm-size-denied-by-policy.png) |

## Lessons learned

- **Check the assignment type every time.** With PIM available, the portal made the new Reader assignment *Eligible, time bound* by default. Jordan saw "Don't have a subscription?" until it was changed to *Active, permanent*. Read only roles can be standing access; roles that change things should be eligible.
- **Test denial with the safest possible write.** A tag write proves Reader is read only without risking anything if the test were wrong.
- **RBAC and Policy are different layers.** RBAC stops the wrong person. Policy stops the wrong thing, even when the right person (an Owner) asks for it.
- **New policies take time.** The assignment took several minutes before it denied requests; test after a short wait.

Next: [PIM and access reviews](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab), where Jordan gets *eligible* Contributor on dev. Run it: [LAB-GUIDE.md](LAB-GUIDE.md).
