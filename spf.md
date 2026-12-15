# SPF

## What does an SPF record do?

SPF (Sender Policy Framework) is a TXT record on your domain that lists the servers allowed to send email for it. A receiving server compares the server a message came from with that list and gets a pass, a fail or something in between.

On its own, SPF checks the hidden "envelope" sender, not the From address your customer reads. DMARC is what ties the result to the visible From line, so SPF matters most as one half of DMARC. The other half is [DKIM](dkim.md).

## How do I check my domain's SPF record?

SPF lives in a TXT record at the root of your domain. Look for the one that starts `v=spf1`.

On macOS or Linux:

```
dig +short TXT example.co.uk
```

On Windows:

```
nslookup -type=TXT example.co.uk
```

You'll often see several TXT records, such as site verification codes for Google or Microsoft. Only the one beginning `v=spf1` is SPF. If none starts that way, the domain has no SPF record. If two do, that's a fault (see below).

The [WebHostGB email deliverability checker](https://www.webhostgb.com/free-tools/email-deliverability-checker/) reads the same record and flags problems, if you'd rather not use a terminal.

## What should the record look like?

Microsoft 365 only:

```
example.co.uk.  TXT  "v=spf1 include:spf.protection.outlook.com -all"
```

Google Workspace only:

```
example.co.uk.  TXT  "v=spf1 include:_spf.google.com ~all"
```

Google Workspace plus a newsletter service and your web server's own address (the include and IP address here are placeholders, so use the values your providers give you):

```
example.co.uk.  TXT  "v=spf1 include:_spf.google.com include:spf.newsletter-service.example ip4:203.0.113.10 ~all"
```

The last term decides what happens to servers that aren't listed. `-all` says fail them, and `~all` says treat them as suspicious (a "softfail"). Either is fine once DMARC is in place. Avoid `?all`, which gives a neutral result as if you had no SPF, and never use `+all`, which lets every server in the world pass.

## What are the common SPF mistakes?

**No SPF record at all.** In the [WebHostGB email security study](https://www.webhostgb.com/articles/uk-small-business-email-security-study-2026/) of 28,707 UK small business domains, checked on 12 November 2026, 26.5% of the domains whose incoming mail went to Google Workspace had no SPF record, against 1.5% of those whose mail went to Microsoft 365. Signing up with either provider doesn't put the record on your domain. Someone has to add it at the DNS provider.

**Two SPF records.** A domain can only have one. With two or more, the SPF check ends in an error, not a pass. The same study found 0.9% of the domains had two or more SPF records. It usually happens when someone adds a new sending service by creating a second record instead of editing the first.

**Going over 10 DNS lookups.** Each `include:`, `a`, `mx`, `exists` and `redirect=` makes the receiving server look up another record, and included records can include more. The SPF standard caps a check at 10 lookups and treats going over as an error. `ip4:`, `ip6:` and `all` don't count. In the [WebHostGB study by trade](https://www.webhostgb.com/articles/uk-small-business-email-spoofing-by-trade-2026/) of 32,859 email domains, checked on 20 November 2026, 1.6% had SPF records that could need more than 10 lookups. Remove includes for services you've stopped using before you add new ones.

**An ending that doesn't fail anything.** The same study found 1.8% ending `?all` and 0.1% ending `+all` or a bare `all`.

**An include that points nowhere.** 1.5% of the domains in that study included a name that returned no SPF record. That's often a service the business stopped using, or a typing mistake, and a check that reaches it ends in an error.

**Forgetting a sender.** Your website's contact form, an invoicing tool, a booking system and a newsletter service may all send mail as your domain. Each needs to be covered by SPF or signed with DKIM for your domain, or its mail will fail DMARC once you enforce it.

## How do I fix SPF on Microsoft 365?

1. Find your DNS provider. This is usually the company you registered the domain with, or your web host. Microsoft 365 doesn't host your DNS unless you moved it there.
2. Look up your current record with `dig` or `nslookup` as above.
3. If there's no `v=spf1` record, add a TXT record at the root (shown as `@` or left blank at most DNS providers) with `v=spf1 include:spf.protection.outlook.com -all`.
4. If there is one, edit it. Add `include:spf.protection.outlook.com` before the `all` term and keep what's already there for your other senders.
5. Delete any second `v=spf1` record.
6. Wait for the change to show in `dig` or the [WebHostGB DNS checker](https://www.webhostgb.com/free-tools/dns-checker/), then send a test message to an outside mailbox and check its headers.

## How do I fix SPF on Google Workspace?

The steps are the same, with Google's include: `v=spf1 include:_spf.google.com ~all`. Verifying the domain in the Admin console is a separate job from publishing SPF, so check the record exists afterwards. If your domain also sends through Microsoft 365 or another service, merge them into one record, not two.

The [WebHostGB SPF record generator](https://www.webhostgb.com/free-tools/spf-record-generator/) builds a single record from a list of senders.

## SPF checklist

- Exactly one TXT record starting `v=spf1`.
- Every service that sends as your domain is covered, or signs with DKIM for your domain.
- No includes for services you no longer use.
- 10 DNS lookups or fewer, counting nested includes.
- Ends `-all` or `~all`, never `?all` or `+all`.
- Checked again whenever you add or drop a service that sends email for you.

---

About WebHostGB: WebHostGB Limited is a UK-based hosting provider of web hosting, domains and business email, at https://www.webhostgb.com/. This guide is licensed under CC BY 4.0.
