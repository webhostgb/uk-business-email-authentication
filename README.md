# UK business email authentication

Plain guides to the three DNS records that decide whether other mail servers trust email from your domain. SPF lists your sending servers, DKIM signs each message and DMARC says what to do with failures. They're written for small UK businesses on Microsoft 365 or Google Workspace, and for whoever ends up looking after their email, often a web designer or IT contractor.

Each guide explains what the record does, how to look it up with `dig` (macOS and Linux) or `nslookup` (Windows), what a correct record looks like, the mistakes our studies turned up most often, and the steps to fix it on each provider. Examples use `example.co.uk`.

## Guides

- [SPF](spf.md): which servers may send email for your domain
- [DKIM](dkim.md): signing each message so it can be checked
- [DMARC](dmarc.md): what receivers should do with mail that fails, and where to send reports
- [Reading DMARC reports](dmarc-reports.md): what an aggregate report contains, why one message can show pass and fail, and what to do about senders you don't recognise
- [FAQ](faq.md): short answers on business email and WordPress security, plus a few on hosting

## Which order should I set them up in?

SPF first, then DKIM, then DMARC on p=none. Read the DMARC reports for a few weeks and fix anything that fails. Then move to quarantine, and later to reject. Moving to quarantine before your genuine mail passes is the one step that can send your own invoices to junk.

## What we found when we checked UK small business domains

WebHostGB has read the public DNS records of tens of thousands of UK small business domains listed on OpenStreetMap. The studies describe the domains we checked rather than every UK business. Each one sets out its method in full.

- 26.5% of the domains whose incoming mail went to Google Workspace had no SPF record, against 1.5% of those whose mail went to Microsoft 365. ([Email security study](https://www.webhostgb.com/articles/uk-small-business-email-security-study-2026/), 28,707 domains, 12 November 2026)
- 0.9% of the domains had two or more SPF records, which makes an SPF check end in an error. (Same study)
- 18.9% of 32,859 UK small business email domains had an enforcing DMARC policy, and 40.9% had one DMARC record set to p=none. ([Study by trade](https://www.webhostgb.com/articles/uk-small-business-email-spoofing-by-trade-2026/), 20 November 2026)
- 55.2% of the domains with a DMARC record didn't ask for DMARC aggregate reports (they had no rua address). (Same study)
- 6,046 of the 11,179 domains whose email goes straight to Microsoft 365 (54.1%) had no DKIM key at the two names Microsoft uses. ([DKIM study](https://www.webhostgb.com/articles/uk-small-business-email-dkim-study-2026/), 12 December 2026)

## Free tools

If you'd rather not use a terminal, these WebHostGB tools read the same records:

- [Email deliverability checker](https://www.webhostgb.com/free-tools/email-deliverability-checker/) for MX records with SPF and DMARC
- [DKIM checker](https://www.webhostgb.com/free-tools/dkim-checker/)
- [SPF record generator](https://www.webhostgb.com/free-tools/spf-record-generator/)
- [DMARC record generator](https://www.webhostgb.com/free-tools/dmarc-record-generator/)
- [DNS checker](https://www.webhostgb.com/free-tools/dns-checker/) to confirm a change is live

## Corrections

Spotted something wrong or out of date? Open an issue or a pull request. Provider screens change, so menu paths in the guides are worth checking against the provider's own help pages.

## Licence

The text in this repository is licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You can copy and adapt it, including commercially, as long as you credit WebHostGB and link to https://www.webhostgb.com/.

## About WebHostGB

WebHostGB Limited is a UK-based hosting provider offering cPanel hosting, WordPress and WooCommerce hosting, domains and business email: https://www.webhostgb.com/.
