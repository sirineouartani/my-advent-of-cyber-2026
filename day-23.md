# ❄️ Day 23: AWS IAM Role Chaining, S3 Enumeration & Lambda Invocation

![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-yellow)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-AWS_IAM_%7C_STS_AssumeRole_%7C_S3_%7C_Lambda-orange)

> Pivoted from a policy-less temporary IAM user in `us-east-1` by chaining IAM role assumptions (`Switch Role` / `sts:AssumeRole`), reading operational artifacts from an S3 bucket, and invoking the `PowerPlantUnlock` Lambda function to restore access.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | Even when an IAM user has no direct policies attached, an `sts:AssumeRole` grant and matching trust policy can chain temporary credentials across S3 and Lambda to unlock protected controls. |
| **What was new for me** | Tracing multi-hop IAM role assumption in the AWS Console (`Switch Role` into a read role for S3, then pivoting to an ops role for Lambda) and verifying both identity policies and trust relationships before assuming. |
| **Where I got stuck** | Nothing tricky—confirming the `us-east-1` region first and inspecting each role's trust policy kept the permission chain clear when testing `PowerPlantUnlock`. |
| **Real-life example** | Over-scoped cross-role chains, unrotated secrets/access codes stored inside S3 objects, and permissive Lambda invocation rights are classic cloud escalation paths that defenders catch with IAM Access Analyzer and CloudTrail. |

---

### 🔍 Core Concepts: IAM Identities & Role Chaining

- **IAM Users vs. Roles:** IAM users are long-term identities (often with console/programmatic credentials), whereas IAM roles have no password of their own and issue temporary credentials via `sts:AssumeRole` when a **trust policy** permits the caller.
- **Role Chaining:** A first assumed role can grant access to data stores (such as S3 objects) that expose secondary role names or operational context—allowing a second role switch if trust relationships allow it.
- **Function-Level Control Plane:** Lambda invocation permissions determine who can trigger control functions (such as `PowerPlantUnlock`) and supply JSON test payloads.

---

### 🛠️ Investigation & Escalation Trail

1. **Baseline IAM Check:** Signed into the AWS Console (`us-east-1`), verified the temporary user had no direct policies or groups, and located a scoped `sts:AssumeRole` entry in its attached policy.
2. **First Role Switch & S3 Discovery:** Verified the target role's permissions and trust relationship, switched roles via the console menu, and browsed the S3 bucket to inspect operational files (`password.txt` and `ops-access.txt`).
3. **Second Role Switch & Lambda Test:** Reviewed the secondary role's permissions and trust policy, switched into that ops role, and tested `PowerPlantUnlock`—first observing the `ACCESS DENIED` response, then invoking with `{"password": "<access_code>"}` to restore the locked components.

---

### 🛡️ Defensive Takeaways

- **Audit Trust Policies & Chaining:** Restrict `Principal` entries in IAM trust policies, enforce MFA/conditions on `sts:AssumeRole`, and alert on anomalous role-chaining sequences in CloudTrail.
- **Keep Secrets Out of S3 & Scope Lambda:** Store credentials in KMS-backed secret managers instead of plain S3 text files, block public/broad bucket access, and apply least privilege to Lambda invoke actions.
