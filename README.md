# Risk-based Conditional Access in Entra ID P2

I built two risk-based Conditional Access policies in my Entra ID P2 lab tenant, tested them on a test user, and followed the whole thing from detection to remediation.

**Live page:** https://manni-live.github.io/SC-300---Risk-based-Conditional-Access-in-Entra-ID-P2/

> Personal lab tenant. Only a test user (Noah Test) was used. No production accounts.

## What I built

- **Sign-in risk policy:** If a sign-in looks risky (Medium or High), the user has to do MFA again. Sign-in frequency is set to every time.
- **User risk policy:** If the account itself is high risk, Entra makes the user remediate it, which means MFA and then a password change.
- **Safe testing:** Both policies only target a test group with one user, and they ran in report-only first, so I couldn't lock myself out.

## Policy settings

| Policy | Applies to | Condition | Control |
|---|---|---|---|
| CA-Risk-SignIn-MFA | SG-Risk-Test | Sign-in risk: Medium, High | Require MFA (authentication strength), sign-in frequency: every time |
| CA-Risk-User-Remediate | SG-Risk-Test | User risk: High | Require risk remediation (sign-in frequency: every time applied automatically) |

## Walkthrough

### 1. Setup

Before touching any policy I needed something safe to test on. I made a test user called Noah, gave him the P2 license, registered MFA for him, and put him in his own group so the policies would only ever hit him and never my admin account. I also checked what Conditional Access policies were already in the tenant so nothing would clash.

![Existing Conditional Access policies in the tenant before I started.](images/p1-00-existing-policies.jpg)

*Existing Conditional Access policies in the tenant before I started.*

![Noah Test created as a normal member user.](images/p1-01-noah-created.jpg)

*Noah Test created as a normal member user.*

![Entra ID P2 assigned to Noah (risk-based policies need it).](images/p1-02-noah-license.jpg)

*Entra ID P2 assigned to Noah (risk-based policies need it).*

![Microsoft Authenticator registered for Noah. He has to have MFA set up before a risk policy can challenge him.](images/p1-03-noah-mfa.jpg)

*Microsoft Authenticator registered for Noah. He has to have MFA set up before a risk policy can challenge him.*

![SG-Risk-Test with Noah as the only member. Both policies target this group.](images/p1-04-risk-test-group.jpg)

*SG-Risk-Test with Noah as the only member. Both policies target this group.*

### 2. Baseline

Quick look at ID Protection before doing anything, so I know it's clean and I can show a before and after.

![ID Protection dashboard before the test.](images/p1-05-idp-dashboard.jpg)

*ID Protection dashboard before the test.*

![Risky users report with nothing flagged yet.](images/p1-06-risky-users-empty.jpg)

*Risky users report with nothing flagged yet.*

### 3. Building the two policies

Microsoft says to keep sign-in risk and user risk in separate policies, so I made two. Both are scoped to SG-Risk-Test and both started in report-only mode so nothing would be enforced until I'd seen how they behaved.

![CA-Risk-SignIn-MFA: assigned to SG-Risk-Test only.](images/p1-07-signin-policy-users.jpg)

*CA-Risk-SignIn-MFA: assigned to SG-Risk-Test only.*

![Sign-in risk condition set to Medium and High.](images/p1-08-signin-policy-conditions.jpg)

*Sign-in risk condition set to Medium and High.*

![Grant control is the built-in Multifactor authentication strength, with sign-in frequency set to every time.](images/p1-09-signin-policy-grant.jpg)

*Grant control is the built-in Multifactor authentication strength, with sign-in frequency set to every time.*

![CA-Risk-User-Remediate: user risk condition set to High.](images/p1-10-user-policy-conditions.jpg)

*CA-Risk-User-Remediate: user risk condition set to High.*

![Grant control is Require risk remediation.](images/p1-11-user-policy-grant.jpg)

*Grant control is Require risk remediation.*

![Both policies created and sitting in report-only.](images/p1-12-both-policies-reportonly.jpg)

*Both policies created and sitting in report-only.*

### 4. Creating some risk

To get a sign-in risk detection I signed in as Noah through Tor Browser. That gave Entra an anonymous IP address to flag.

![Risk detections shows Noah's sign-ins from Tor flagged.](images/p1-13-risk-detection.jpg)

*Risk detections shows Noah's sign-ins from Tor flagged.*

![Detection type is Anonymous IP address, flagged High and detected in real time. The IP location is Sweden, which is the Tor exit node.](images/p1-14-detection-details.jpg)

*Detection type is Anonymous IP address, flagged High and detected in real time. The IP location is Sweden, which is the Tor exit node.*

![The same sign-in in Noah's sign-in log, showing a German IP and location.](images/p1-15-risky-signin.jpg)

*The same sign-in in Noah's sign-in log, showing a German IP and location.*

### 5. What the policies would have done

Report-only mode lets you see how a policy would have applied without actually blocking anyone. This is where I checked my work before turning anything on.

![Report-only tab. CA-Risk-SignIn-MFA shows it would have required action (MFA). CA-Risk-User-Remediate shows Not applied because Noah's user risk hadn't hit the policy level yet.](images/p1-16-reportonly-result.jpg)

*Report-only tab. CA-Risk-SignIn-MFA shows it would have required action (MFA). CA-Risk-User-Remediate shows Not applied because Noah's user risk hadn't hit the policy level yet.*

### 6. User risk

The Tor sign-in only raised sign-in risk, so the user risk policy had nothing to act on yet. I opened Noah in Risky users to look at his risk level and the timeline.

![Risky user details for Noah. The timeline shows the anonymous IP risk event and the admin actions (confirm compromised, dismiss, reset password) are available at the top.](images/p1-17-confirm-compromised.jpg)

*Risky user details for Noah. The timeline shows the anonymous IP risk event and the admin actions (confirm compromised, dismiss, reset password) are available at the top.*

![Risky users list showing Noah At risk with a Medium risk level.](images/p1-18-noah-high-risk.jpg)

*Risky users list showing Noah At risk with a Medium risk level.*

### 7. Turning it on

Once I'd reviewed the report-only results I switched both policies to On and signed in as Noah again.

![Both risk policies now show On in the policy list.](images/p1-19-policies-on.jpg)

*Both risk policies now show On in the policy list.*

![Noah gets forced to update his password at sign-in.](images/p1-21-password-change.jpg)

*Noah gets forced to update his password at sign-in.*

![After that Noah gets into My Apps.](images/p1-22-myapps-success.jpg)

*After that Noah gets into My Apps.*

### 8. Checking it worked

Last step is proving the remediation actually landed, so I went back to the reports.

![Risky users now shows Noah as Remediated with a risk level of None.](images/p1-23-noah-remediated.jpg)

*Risky users now shows Noah as Remediated with a risk level of None.*

![Noah's sign-in log. The Conditional Access column shows Success on the sign-ins after the policies went on.](images/p1-25-enforced-ca-result.jpg)

*Noah's sign-in log. The Conditional Access column shows Success on the sign-ins after the policies went on.*

## Problems I ran into

**Couldn't assign the license to Noah.** I got an error about an invalid usage location. A user has to have a usage location set before you can license them. I set it to Canada and it went through. I only have one P2 license, so I also had to move it from my admin account over to Noah while I tested.

**Policy said Not applied for user risk.** In report-only, CA-Risk-User-Remediate showed Not applied. Noah's overall user risk came back as Medium and the policy was set to High only, so it never matched. This was a good reminder that risk levels matter a lot and you have to check them against what your policy is actually set to. I went back into the policies and adjusted them before I ran the enforcement test.

**Noah wasn't showing up as remediated.** Risky users kept showing no results after I remediated him. The default filters (Status: Active and a couple of risk states) hide remediated users. Once I set risk state, risk level and status to show everything, he showed up as Remediated.

**Finding the right sign-in.** Noah had a pile of sign-ins in the logs at the same time. I matched the Tor sign-in to the detection by IP address and time to find the right one.

## What I took from it

- Risk-based access now lives in Conditional Access. The old Identity Protection risk policies were retired on October 1, 2026.
- Sign-in risk and user risk should be separate policies.
- Report-only first, enforce second. It shows you what a policy would do before it can hurt anyone.
- Scope pilots to a test group. That's what keeps you from locking yourself out.
- MFA registration has to be done before a user can be challenged by a risk policy.

## Skills

Microsoft Entra ID P2, Conditional Access, Entra ID Protection, Risk-based policies, Report-only mode, MFA, Authentication strength, Risk remediation, Sign-in and audit logs

---
*Lab environment only. All users and data are test data.*
