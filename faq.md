# Questions small UK businesses ask about email, WordPress and hosting

Short answers, with links to the WebHostGB studies behind the figures. Each study read public records for UK small businesses listed on OpenStreetMap, so its figures describe the domains or sites it checked, not every UK business.

## Business email

### Do I need SPF, DKIM and DMARC for a small business?

If you send email from your own domain, yes. They're free DNS records that let other mail servers tell your real email from a fake using your address, and Gmail and Yahoo have required SPF and DMARC from bulk senders since February 2024. The [SPF](spf.md), [DKIM](dkim.md) and [DMARC](dmarc.md) guides in this repository cover each one.

### Does Microsoft 365 or Google Workspace set up SPF and DMARC for me?

Signing up doesn't put the records on your domain. Someone has to add them at your DNS provider, which is usually your domain company or web host. In the [WebHostGB email security study](https://www.webhostgb.com/articles/uk-small-business-email-security-study-2026/) of 28,707 domains checked on 12 November 2026, 26.5% of the domains whose incoming mail went to Google Workspace had no SPF record, against 1.5% of those whose mail went to Microsoft 365.

### Why is my Microsoft 365 email not signed with DKIM?

Microsoft doesn't sign mail from your own domain until you set DKIM up for it: two CNAME records at your DNS provider, then a switch in the Defender portal. The [WebHostGB DKIM study](https://www.webhostgb.com/articles/uk-small-business-email-dkim-study-2026/) found 6,046 of the 11,179 UK small business domains whose email goes straight to Microsoft 365 (54.1%) had no DKIM key at the two names Microsoft uses, when it checked on 12 December 2026.

### Is a DMARC policy of p=none enough?

It's a starting point that asks receiving servers to take no action on email that fails. Use its reports to confirm your genuine email passes, then move to quarantine and later reject. In the [WebHostGB study by trade](https://www.webhostgb.com/articles/uk-small-business-email-spoofing-by-trade-2026/), 40.9% of 32,859 domains had one DMARC record set to p=none and 18.9% had an enforcing policy.

### Which trades are most and least likely to enforce DMARC?

Of 21 trades in the same study, hairdressers and barbers had the lowest share with an enforcing DMARC policy (8.0% of their email domains) and solicitors the highest (40.0%). The records can't tell us why the trades differ.

### Is it fine to use a Gmail address for my business?

It works, but anyone can set up a free address that looks like yours, and a customer has no easy way to tell them apart. The [WebHostGB free email addresses study](https://www.webhostgb.com/articles/uk-small-business-free-email-addresses-study-2026/) found 3,025 of the 30,985 UK small business websites it checked (9.8%) gave customers a Gmail, Hotmail or similar personal email address. 1,890 of the 2,708 sites showing only a personal address (69.8%) had MX records on their own domain, so the domain was already set up to receive email.

### How do I check my own domain's email records?

Use `dig` or `nslookup` as shown in the guides, or put the domain into the [WebHostGB email deliverability checker](https://www.webhostgb.com/free-tools/email-deliverability-checker/), which shows MX, SPF and DMARC together. For DKIM, use the [DKIM checker](https://www.webhostgb.com/free-tools/dkim-checker/) or read the headers of a message you've sent to a Gmail account.

## WordPress security

### How often should I update WordPress plugins?

Check at least once a month, and install security fixes as soon as you see them. The [WebHostGB WordPress plugins study](https://www.webhostgb.com/articles/uk-small-business-wordpress-plugins-study-2026/) found 2,366 of the 10,537 UK small business WordPress sites it checked (22.5%) ran at least one plugin or theme version with a known vulnerability that had been fixed at least 90 days before the check on 26 November 2026.

### Does updating WordPress also update my plugins and theme?

No. WordPress updates don't touch your plugins or theme. Each has its own updates, on the Plugins and Themes screens. A site can run the latest WordPress and still have a plugin that's years out of date.

### Why is my paid theme not updating?

Paid themes usually update through the theme maker's own licence system, not through wordpress.org, so an expired or missing licence key can stop updates. In the same study, all four plugins or themes read on 100 or more sites that had more than 40% of those sites on a version with a vulnerability fixed at least 90 days earlier were paid themes: Salient (59.6% of 171 sites), Enfold (59.2% of 103), Avada (51.5% of 198) and Flatsome (42.6% of 148).

### Does a plugin with a known vulnerability mean my site has been hacked?

No. It means a weakness has been published for that version, and whether it can be used on your site depends on the flaw and how the site is set up. Updating to the fixed version closes it either way.

### Should I hide my plugin version numbers?

Hiding them doesn't remove the weakness, it only hides the number. Updating is the fix. Deleting plugins you don't use helps too, because a deactivated plugin's files are still on the server.

## Websites and domains

### What happens if I let my .co.uk domain expire?

Under Nominet's rules the domain keeps working for the first 30 days after expiry and can still be renewed. At 30 days it's suspended and the website and email stop working, at 90 days the registrar can no longer renew it, and at 95 days it's cancelled and released for anyone to register. The [WebHostGB lapsed domains study](https://www.webhostgb.com/articles/uk-small-business-lapsed-domains-study-2026/) found 243 of the 28,429 addresses that loaded (0.9%) showed gambling content when checked on 12 November 2026.

### Should I keep an old business domain I no longer use?

We'd keep it for as long as the address appears on listings or printed material, or is the login for any online account. Point it at your current website and turn on automatic renewal. The [WHOIS lookup](https://www.webhostgb.com/free-tools/whois-lookup/) shows when a domain expires.

### Do I need a cookie banner if my site uses analytics?

It depends what the tracking does. Advertising pixels need consent before they load. Since 5 February 2026, PECR has had an exception for analytics used only to count how the site is used so you can improve it, provided visitors are told what it does and can object, and the ICO reads that exception narrowly. The [WebHostGB cookie consent study](https://www.webhostgb.com/articles/uk-small-business-website-cookie-consent-study-2026/) sets out the rules and found that of the homepages with a cookie banner (48.8% of the 5,280 loaded on 20 November 2026), 43.4% still started tracking before the visitor had answered it.

### How do I know if my website has an HTTPS problem?

Load it in a private browser window and look for a warning before the page appears. In the [WebHostGB check of 958 UK small business websites](https://www.webhostgb.com/articles/uk-small-business-websites-study-2026/) on 12 November 2026, 99 of the 794 that loaded (12.5%, about 1 in 8) had an HTTPS problem, including 43 (5.4%) with a certificate error that makes browsers show a security warning.

## About WebHostGB

WebHostGB Limited is a UK-based hosting provider, with its registered office in London (company number 10816828). It provides cPanel, WordPress and WooCommerce hosting, domains and business email, with free migration and SSL. Backups are taken every six hours with 14-day off-site rolling retention, covering files, databases and email. Support is by ticket and email 24/7/365 with engineer help, by live chat 24/7, and by phone for technical support during normal trading hours. Website: https://www.webhostgb.com/.
