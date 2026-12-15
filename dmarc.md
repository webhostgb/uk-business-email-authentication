# DMARC

## What does a DMARC record do?

DMARC links SPF and DKIM to the address your customer sees in the From line, and tells receiving servers what you'd like done with mail that fails. A message passes DMARC if it passes [SPF](spf.md) or [DKIM](dkim.md) for a domain that matches the From domain. That matching is called alignment.

When a message fails, your policy asks for one of three things:

- `p=none`: take no action, but send me reports.
- `p=quarantine`: put it in junk.
- `p=reject`: refuse it.

Receiving servers make the final decision. Some junk suspicious mail without being asked and some ignore DMARC, but the policy is the one instruction you get to give them.

## How do I check my DMARC record?

The record is a TXT record at `_dmarc` in front of your domain.

On macOS or Linux:

```
dig +short TXT _dmarc.example.co.uk
```

On Windows:

```
nslookup -type=TXT _dmarc.example.co.uk
```

You want exactly one answer, starting `v=DMARC1`. No answer means no DMARC record. The [WebHostGB email deliverability checker](https://www.webhostgb.com/free-tools/email-deliverability-checker/) shows the DMARC record next to MX and SPF.

## What should a DMARC record look like?

Starting out, with reports:

```
_dmarc.example.co.uk.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.co.uk"
```

Once your genuine mail passes:

```
_dmarc.example.co.uk.  TXT  "v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@example.co.uk"
```

The end point:

```
_dmarc.example.co.uk.  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.co.uk"
```

`rua=` is where receiving servers send aggregate reports. These are usually daily XML files listing which servers sent mail using your domain and whether each passed. If the address is on a different domain (a reporting service, say), that domain has to publish a record agreeing to receive them, which reporting services set up on their side.

## Is p=none enough?

No. It's the right place to start, because the reports show every service sending as you before anything gets junked. But it asks receiving servers to do nothing with a fake, so treat it as a few weeks of checking, not a finished setup.

In the [WebHostGB study by trade](https://www.webhostgb.com/articles/uk-small-business-email-spoofing-by-trade-2026/), which read the DNS records of 32,859 UK small business email domains on 20 November 2026, 18.9% had an enforcing DMARC policy and 40.9% had one DMARC record set to p=none. The domains without an enforcing policy split almost evenly between no DMARC record at all (39.0%) and p=none.

## What are the common DMARC mistakes?

**Staying on p=none for good.** From DNS alone there's no telling which of those 40.9% were partway through a planned move and which had stopped, but p=none was the single biggest group.

**No reporting address.** The same study found 55.2% of the domains with a DMARC record didn't ask for aggregate reports, because they had no rua address. Without reports it's hard to confirm all your genuine mail passes, and that's the evidence you need before moving to quarantine.

**Two DMARC records.** Receivers are meant to act as if there were none. 0.4% of the domains in the study had two.

**Using pct= to go halfway.** The study found 0.9% with a DMARC record that had pct= below 100. The current DMARC standard, published in May 2026, drops pct= and adds a testing flag, t=y, instead. Once you're enforcing, leave both out.

**Enforcing too early.** Move to quarantine before every sender passes and your own invoices or newsletters can land in junk.

## How do I set up DMARC with Microsoft 365?

DMARC goes in your DNS, not in the Microsoft 365 admin screens.

1. Check SPF includes `spf.protection.outlook.com` and that DKIM is switched on for your domain.
2. Add a TXT record named `_dmarc` with `v=DMARC1; p=none; rua=mailto:` and an address you'll read, or one from a reporting service.
3. Read the reports for a few weeks. Look for anything that fails: a contact form, a CRM, an invoicing run that only goes out monthly.
4. Fix each sender with SPF or DKIM for your domain.
5. Change `p=none` to `p=quarantine`. After a few weeks with no problems, change it to `p=reject`.

## How do I set up DMARC with Google Workspace?

The same five steps, with Google's SPF include (`_spf.google.com`) and DKIM started from the Admin console. In the [WebHostGB email security study](https://www.webhostgb.com/articles/uk-small-business-email-security-study-2026/) of 28,707 domains checked on 12 November 2026, 45.4% of Google Workspace domains had no DMARC record, the highest of any provider group, so check yours is there before anything else.

The [WebHostGB DMARC record generator](https://www.webhostgb.com/free-tools/dmarc-record-generator/) writes the record for you.

## What doesn't DMARC cover?

It protects your exact domain, and its subdomains depending on the records you publish. It doesn't stop a lookalike domain such as example-ltd.co.uk, a free address using your business name, or a stranger using your name as the display name on their own address. A "call us before paying" line about bank details on invoices covers the gap DMARC leaves.

## DMARC checklist

- One TXT record at `_dmarc`, starting `v=DMARC1`.
- A `rua=` address that someone reads, or a reporting service.
- SPF and DKIM pass, aligned with your domain, for every service that sends as you.
- p=none for a few weeks, then quarantine, then reject.
- No pct= or t=y once you're enforcing.
- Reviewed whenever you add a new sending service.

---

About WebHostGB: WebHostGB Limited is a UK-based hosting provider of web hosting, domains and business email, at https://www.webhostgb.com/. This guide is licensed under CC BY 4.0.
