# DKIM

## What does DKIM do?

DKIM (DomainKeys Identified Mail) puts a digital signature in the headers of each message you send. The receiving server fetches a public key from your DNS and uses it to check that the message came from your domain and wasn't changed on the way.

SPF usually fails when a message is forwarded and DKIM often survives it, so DKIM is the steadier way to pass [DMARC](dmarc.md).

## Where does the key live in DNS?

Each key sits at a name made of a selector, then `_domainkey`, then your domain:

```
<selector>._domainkey.example.co.uk
```

The selector is chosen by whoever signs the mail. The ones you'll meet most often:

- Microsoft 365: `selector1` and `selector2`, published as CNAME records that point to keys Microsoft holds.
- Google Workspace: `google` by default, published as a TXT record. Admins can choose a different prefix.
- Other services (newsletter tools, invoicing software, your web host's mail server) use their own selectors.

There's no standard way to list every selector a domain has. To find the one a sender uses, look at the `s=` value in the DKIM-Signature header of a message it sent.

## How do I check if my domain has DKIM?

Microsoft 365, on macOS or Linux:

```
dig +short CNAME selector1._domainkey.example.co.uk
dig +short CNAME selector2._domainkey.example.co.uk
dig +short TXT selector1._domainkey.example.co.uk
```

The last command follows the CNAME and should return a TXT record containing `v=DKIM1` and a long `p=` value.

On Windows:

```
nslookup -type=CNAME selector1._domainkey.example.co.uk
nslookup -type=TXT selector1._domainkey.example.co.uk
```

Google Workspace:

```
dig +short TXT google._domainkey.example.co.uk
nslookup -type=TXT google._domainkey.example.co.uk
```

To test whether mail is signed, send a message from your business address to a personal Gmail account, open it, choose **Show original** from the three-dot menu and read the DKIM line. "PASS with domain example.co.uk" means it's working. The [WebHostGB DKIM checker](https://www.webhostgb.com/free-tools/dkim-checker/) looks up a selector for you.

## What do the records look like?

Microsoft 365 (copy the targets from the Defender portal; this is the general shape, and newer domains may be given a different target format):

```
selector1._domainkey.example.co.uk.  CNAME  selector1-example-co-uk._domainkey.yourtenant.onmicrosoft.com.
selector2._domainkey.example.co.uk.  CNAME  selector2-example-co-uk._domainkey.yourtenant.onmicrosoft.com.
```

Google Workspace (key shortened here):

```
google._domainkey.example.co.uk.  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOC..."
```

## Why does Microsoft 365 not sign my email with my domain?

Because DKIM for your own domain isn't switched on until you set it up. Microsoft's [DKIM setup page](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dkim-configure) says outbound mail from a custom domain isn't signed with DKIM until you set it up for that domain. Mail from the onmicrosoft.com address Microsoft gives you at the start is signed automatically, so a test from that address proves nothing about your own domain.

In the [WebHostGB DKIM study](https://www.webhostgb.com/articles/uk-small-business-email-dkim-study-2026/), which looked up DNS records on 12 December 2026, 6,046 of the 11,179 UK small business domains whose email goes straight to Microsoft 365 (54.1%) had no DKIM key at the two names Microsoft uses.

## What are the common DKIM mistakes?

**Adding the records and never pressing the switch.** Microsoft 365 needs two CNAME records and then the portal switch. The same study found 230 of those Microsoft 365 domains had DKIM records with no key at the end of them, which usually means the setup was started but not finished.

**Generating a Google key and never starting authentication.** Google asks you to publish the TXT record and then click **Start authentication** as a separate step. A key in DNS doesn't prove signing is on. The study found 31.1% of Google Workspace domains had a key at Google's default name, and because admins can pick another name, it couldn't say how many of the rest had none.

**A long key split badly.** A 2048-bit key is longer than 255 characters, which is the limit for a single string in a TXT record. Most DNS control panels split it for you. Some don't, and a key pasted with a stray space or a missing chunk won't verify. Check it with `dig` after saving.

**Assuming one key covers everything.** Each service that sends as your domain signs with its own key. Setting it up with your mailbox provider doesn't cover your newsletter tool.

## How do I set up DKIM on Microsoft 365?

1. Open the Microsoft Defender portal at security.microsoft.com.
2. Go to **Email & collaboration**, then **Policies & rules**, **Threat policies** and **Email authentication settings**, and choose the **DKIM** tab.
3. Select your domain. The portal shows two CNAME records.
4. Add both at your DNS provider, exactly as shown.
5. Once `dig` returns them, go back to the portal and switch DKIM on for the domain.
6. Send a test message and check the headers for a DKIM pass with your domain.

## How do I set up DKIM on Google Workspace?

1. In the Admin console, choose **Apps**, **Google Workspace**, **Gmail** and **Authenticate email**.
2. Choose your domain and click **Generate New Record**. Pick a 2048-bit key unless your DNS provider can't hold one.
3. Add the result at your DNS provider as a TXT record at `google._domainkey`.
4. Wait for it to appear in `dig`, then come back and click **Start authentication**.
5. Send a test message and check the headers.

## DKIM checklist

- Every service that sends as your domain signs with a key for your domain.
- Microsoft 365: both selector CNAMEs published and DKIM switched on in the portal.
- Google Workspace: key published and **Start authentication** clicked.
- A test message shows "PASS" with your own domain, not onmicrosoft.com or a provider's domain.
- Checked again after adding a new sending service.

---

About WebHostGB: WebHostGB Limited is a UK-based hosting provider of web hosting, domains and business email, at https://www.webhostgb.com/. This guide is licensed under CC BY 4.0.
