# Lab guide: Azure RBAC, custom role and Policy

**Time:** 40 to 45 min, plus a 15 minute wait for the policy. **Cost:** free, no VMs are created.
**Skills:** least privilege role assignments, custom roles, Azure Policy guardrails, tagging, access verification.

Uses your Lakeview tenant and Azure subscription. 📸 = screenshot. Redact the subscription ID, object IDs, tenant domain, and anything personal on the VM review page (name, email, phone).

## Before you start

- [ ] **Your Lakeview Health Entra tenant and Azure subscription.** Sign in as your Global Admin.
- [ ] **Authenticator app**: Jordan Lee registers Microsoft Authenticator at first sign in because CA001 requires MFA. Add him as a second account in the same app.

**Software:** none. Everything is in the portal.

## Part 1: Least privilege (15 min)

**1. Test user and resource groups.** Entra admin center > Users > New user: `jordan.lee`, display name **Jordan Lee**, job title **Junior Developer**. Azure portal > Resource groups > create `rg-lakeview-dev` (tag `environment: dev`) and `rg-lakeview-prod` (tag `environment: prod`) in the same region.
*Why tags:* they let finance report cost by environment and tell on call who owns what.

**2. Reader on prod only.** `rg-lakeview-prod` > Access control (IAM) > Add role assignment > **Reader** > Jordan.
On the **Assignment type** tab choose **Active** and **Permanently assigned**. With PIM available the portal defaults to *Eligible*, which leaves Jordan with no working access.

**3. Prove it.**
- Access control (IAM) > Check access > Jordan: Reader on this resource. 📸
- Private window, sign in as `jordan.lee@<tenant>`: Resource groups lists only `rg-lakeview-prod`. 📸
- As Jordan: `rg-lakeview-prod` > Tags > add `owner: jordan` > Apply. It fails with **AuthorizationFailed** on `Microsoft.Resources/tags/write`. Open the error details. 📸

## Part 2: Custom role (10 min)

**4. Create "Lakeview VM Operator".** Subscription > Access control (IAM) > Add > **Add custom role** > Start from scratch. Name and description from [`roles/lakeview-vm-operator.json`](roles/lakeview-vm-operator.json). On the **JSON** tab > Edit, replace `"actions": []` with the seven actions in that file > Save > Review + create.
*Why:* built in Virtual Machine Contributor can create and delete VMs. This role can only read and power them on or off.
📸 Roles tab showing the CustomRole, and its Permissions list.

CLI alternative (Cloud Shell, Bash):
```bash
SUB=$(az account show --query id -o tsv)
sed -i "s/<subscription-id>/$SUB/" lakeview-vm-operator.json
az role definition create --role-definition @lakeview-vm-operator.json
```

## Part 3: Policy guardrail (10 min, plus a wait)

**5. Allowed VM sizes.** Policy > Assignments > Assign policy > scope `rg-lakeview-dev` > **Allowed virtual machine size SKUs** > name `Allowed VM sizes - dev` > parameters `Standard_B1s`, `Standard_B2s` > non compliance message *Only B1s and B2s VM sizes are allowed in dev. Request larger sizes from the platform team.* > Create. 📸 the Assignments list.

**6. Test the deny.** Wait about 15 minutes. Virtual machines > Create > `rg-lakeview-dev`, name `vm-dev-policy-test`, Ubuntu, size **Standard_D2as_v5**, password auth, no public inbound ports > Review + create. Validation fails with **RequestDisallowedByPolicy** and your message. 📸 Crop out the contact details on the review page. **Cancel; don't create it.**
*Why:* RBAC decides who can act. Policy decides what anyone is allowed to build.

**7. Test the custom role both ways (15 min, a few cents).** As admin, create `vm-dev-ops-test` in `rg-lakeview-dev` with an allowed size (if B1s and B2s are unavailable, add `Standard_B2ats_v2` to the policy first). Assign **Lakeview VM Operator** to Jordan on `rg-lakeview-dev`, Active. As Jordan: **Restart** succeeds 📸, **Delete** fails with AuthorizationFailed on `virtualMachines/delete` 📸. Then delete the VM and its disk, NIC and IP, and remove Jordan's assignment.

**8. Write it up.** Update [`docs/rbac-matrix.md`](docs/rbac-matrix.md) and the README results. Keep Jordan and both resource groups for the PIM lab.

## Interview talking points

- **"How do you apply least privilege in Azure?"** Smallest role at the smallest scope, verified from the user's side, and a safe write test to prove read only really is read only.
- **"Eligible or active?"** Read only roles can be standing. Anything that can change resources is eligible through PIM with justification and a time limit.
- **"Why a custom role?"** Built in roles bundle create and delete with operate. On call needs to restart a VM, not delete it.
- **"RBAC vs Policy?"** RBAC stops the wrong person; Policy stops the wrong resource, even for an Owner.
