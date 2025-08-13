# Adding a New Domain for Sending Emails via AWS SES & Postfix (Single Relayhost)

## 1. Overview
This document outlines the process for adding a new domain to an existing email-sending infrastructure where:

- AWS SES is used as the SMTP relay.
- A single Postfix server handles sending for multiple domains.
- DNS is hosted in Route 53.
- We use a **Custom MAIL FROM domain** to ensure SPF/DKIM/DMARC alignment.

**Assumptions:**
- AWS SES is already in production mode.
- Postfix is already configured for multi-domain sending — no changes to Postfix are required for adding a new domain.
- You have IAM permissions to manage SES and Route 53 records.

---

## 2. Prerequisites

### Required AWS IAM Permissions
The IAM user/role performing this must have permissions for:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ses:CreateEmailIdentity",
        "ses:VerifyDomainIdentity",
        "ses:VerifyDomainDkim",
        "ses:PutEmailIdentityMailFromAttributes",
        "ses:GetIdentityVerificationAttributes",
        "route53:ListHostedZones",
        "route53:GetHostedZone",
        "route53:ChangeResourceRecordSets"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## 3. Steps to Add a New Domain

### Step 1 — Create a New Identity in AWS SES
We first create a verified identity in SES for the new domain we want to send from. This ensures that SES is authorized to send emails on behalf of that domain.

#### Example Implementation
In this example, we will add the domain `incredvalueplus.com` to SES in the **Oro AWS account**.

#### Procedure
1. **Open AWS SES**
   - Go to AWS Management Console → Amazon SES.
   - In the left navigation menu, click **Verified Identities**.
   - Click **Create identity**.

2. **Choose Identity Type**
   - Select **Domain** as the identity type.
   - Enter the full domain name — for our example:
     ```
     incredvalueplus.com
     ```

3. **Select Options**
   - **Enable DKIM signing** — ✅ Check this.
   - **Publish DNS records to Route 53** — ⚠️ Skip this in our case, because the domain’s hosted zone is in the **incredvalueplus AWS account**, not the Oro AWS account where we’re creating the identity. SES cannot auto-publish the DNS records across accounts. We will manually add them later in Route 53.
   - **Enable Email From domain (Custom MAIL FROM)** — ✅ Check this.

4. **DKIM Settings**
   - **DKIM type:** Select **Easy DKIM** (simpler setup, SES manages DKIM keys automatically).
   - **DKIM signing key length:** Choose **2048-bit** (more secure than 1024-bit).

   **About DKIM:**
   DomainKeys Identified Mail (DKIM) is an email authentication method. It allows the receiver to verify that an email was indeed sent and authorized by the owner of that domain. SES adds a cryptographic signature to outgoing emails, and the receiving server verifies this signature using the public key in your DNS CNAME records.

5. **Custom MAIL FROM Domain**
   - Enter a subdomain to use as the MAIL FROM address. This ensures SPF and DMARC alignment.
   - Example:
     ```
     mail.incredvalueplus.com
     ```
     If your sending address is `noreply@incredvalueplus.com`, the MAIL FROM domain ensures that bounce messages and SPF checks align with your sending domain.

6. **About DMARC (Optional)**
   DMARC (Domain-based Message Authentication, Reporting & Conformance) builds on SPF and DKIM. It tells receiving mail servers how to handle emails that fail authentication checks. It also allows you to receive reports about fraudulent email activity for your domain. We will set up DMARC after SPF/DKIM are in place.

7. **Create the Identity**
   - Click **Create identity**.
   - SES will now show you the DNS records you need to add manually to Route 53 in the `incredvalueplus` account.

**Result:**
At the end of this step, you will have:
- An SES identity for `incredvalueplus.com`
- Generated DKIM CNAME records
- An SPF record for the MAIL FROM domain
- (Optional) DMARC TXT record

---

### Step 2 — Collect the Required DNS Records
Once created, SES will provide:
- **3 CNAME records** for DKIM
- **1 TXT record** for domain verification
- **1 TXT record** for MAIL FROM SPF
- **1 TXT record** for DMARC (if you set it) — optional

#### Example:
| Type  | Name                              | Value / Target                                     |
|-------|-----------------------------------|----------------------------------------------------|
| CNAME | abc123._domainkey.example.com     | abc123.dkim.amazonses.com                          |
| CNAME | def456._domainkey.example.com     | def456.dkim.amazonses.com                          |
| CNAME | ghi789._domainkey.example.com     | ghi789.dkim.amazonses.com                          |
| TXT   | example.com                       | "v=spf1 include:amazonses.com -all"                |
| TXT   | mail.example.com                  | "v=spf1 include:amazonses.com -all"                |
| TXT   | _dmarc.example.com *(optional)*   | "v=DMARC1; p=none; rua=mailto:dmarc@example.com"   |

---

### Step 3 — Add the Records to Route 53
Once SES generates the DNS records for the new domain, we need to manually add them in Route 53 under the hosted zone for that domain.

#### Procedure
1. **Open Route 53**
   - Go to AWS Management Console → Route 53 → Hosted Zones.

2. **Select the Correct Hosted Zone**
   - From the list of hosted zones, select the one matching your new domain.
   - Example: If you are adding `incredvalueplus.com` to SES, choose the hosted zone named `incredvalueplus.com`.

3. **Add Each Record from SES**
   - Click **Create record**.
   - For each record SES provided, fill in:
     - **Record name** → The `Name` field from SES output (e.g., `abc123._domainkey.incredvalueplus.com`).
     - **Record type** → Choose exactly as SES specifies (e.g., `CNAME`, `TXT`).
     - **Value** → The target value from SES (e.g., `abc123.dkim.amazonses.com`).

4. **TTL (Time to Live) Settings**
   - **CNAME records** (for DKIM): Use **1800 seconds** (30 minutes). SES recommends this as a balance between propagation speed and DNS caching efficiency.
   - **TXT records** (SPF, domain verification, DMARC): Use **300 seconds** (5 minutes) for faster propagation during initial setup.

5. **Routing Policy**
   - Choose **Simple routing**.

6. **Repeat for All Records**
   - SES typically provides:
     - 3 CNAME records (DKIM)
     - 1 TXT record (domain verification)
     - 1 TXT record (SPF for MAIL FROM domain)
     - (Optional) 1 TXT record (DMARC)

7. **Save Changes**
   - Once all records are entered, click **Create records** to save them.

✅ **Pro Tip:**
After adding the records, you can verify them from your terminal before waiting for SES:
```bash
dig CNAME abc123._domainkey.incredvalueplus.com
dig TXT incredvalueplus.com
```

---

### Step 4 — Wait for SES Verification
- DNS propagation can take a few minutes to a few hours.
- In SES, refresh the **Verified Identities** page until:
  - **Domain verification status** = **Success**
  - **DKIM status** = **Verified**

Only after both are verified will the domain be able to send via SES.

---

## 4. Common Issues & Resolutions

| Issue | Cause | Resolution |
|-------|-------|------------|
| **Domain not verifying in SES** | DNS propagation delay or incorrect record entry | Double-check DNS entries in Route 53. Ensure there are no extra spaces, quotes, or incorrect TTLs. Wait up to 24 hours. |
| **DKIM status stays “pending”** | CNAME records not propagating | Verify CNAME records exactly match SES output. Use `dig` to confirm. |
| **SPF alignment failed** | MAIL FROM domain doesn’t match or SPF not published | Ensure MAIL FROM record exists and points to `include:amazonses.com`. |
| **Emails going to spam** | Missing DMARC or low domain reputation | Add DMARC record, ensure DKIM/SPF pass, and maintain sending best practices. |
| **SES verification succeeded but still cannot send** | Postfix not routing through SES | In our setup, Postfix is already configured; check `/var/log/mail.log` for SMTP errors. |

---

## 5. Recommendations
- Use a consistent MAIL FROM naming pattern across domains (e.g., `noreply.example.com`) for easier management.
- Keep TTL for DNS records low (e.g., 300 seconds) during setup for faster propagation.
- Maintain a list of verified domains with verification and DKIM status for quick reference.
- Optional testing after verification:
```bash
echo "Test email body" | mail -s "Test Subject" you@example.com
```