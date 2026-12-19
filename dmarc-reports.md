# Reading DMARC aggregate reports

## What is a DMARC aggregate report?

Once your [DMARC](dmarc.md) record has a `rua=` address, the big mailbox providers start sending you reports. Google sends them. So do Microsoft and Yahoo, along with plenty of smaller providers. Each one covers roughly a day and lists every server that sent mail using your domain to that provider, with the number of messages and whether they passed.

They arrive as email attachments containing zipped or gzipped XML, which nobody enjoys reading raw. But a small business only gets a few a day, and you can learn most of what they say in ten minutes once you know where to look.

## How do I open one?

Save the attachment and unpack it:

```
unzip google.com!example.co.uk!1797465600!1797551999.zip
gunzip enterprise.protection.outlook.com!example.co.uk!1797465600!1797551999.xml.gz
```

The file name starts with the reporting provider and your domain. After those come the start and end of the period, in Unix time. To turn those numbers into dates, use `date -r 1797465600` on macOS or `date -d @1797465600` on Linux.

## What's in the report?

There are three parts. The first, `report_metadata`, says who sent it and which period it covers. The second, `policy_published`, repeats the DMARC record the provider found for your domain, which is a quick way to confirm it read the record you meant it to.

The third part matters most. It holds one `record` block per sending server:

```xml
<record>
  <row>
    <source_ip>203.0.113.25</source_ip>
    <count>14</count>
    <policy_evaluated>
      <disposition>none</disposition>
      <dkim>fail</dkim>
      <spf>fail</spf>
    </policy_evaluated>
  </row>
  <identifiers>
    <header_from>example.co.uk</header_from>
  </identifiers>
  <auth_results>
    <spf>
      <domain>mailer.example-crm.com</domain>
      <result>pass</result>
    </spf>
  </auth_results>
</record>
```

Read it like this. Fourteen messages came from 203.0.113.25 with `example.co.uk` in the From line. `disposition` is what the provider did with them, and `none` here means delivered as normal, because the policy is still p=none.

## Why does it say pass and fail for the same message?

This is where most people get stuck. The two blocks answer different questions.

`auth_results` holds the raw checks. In the example, SPF passed, but for `mailer.example-crm.com`, the CRM's own domain.

`policy_evaluated` holds the DMARC result, which only counts a pass for a domain that matches your From domain. That matching is called alignment. The CRM passed SPF for its own domain, which doesn't help you, so DMARC records SPF as `fail`. With no DKIM signature for `example.co.uk` either, the message fails DMARC.

So a row showing `fail` in `policy_evaluated` doesn't have to be a forgery. Often it's a service you pay for that hasn't been set up to send as your domain.

## How do I list every sender quickly?

With several reports, a short script is faster than scrolling. This prints one line per record:

```python
import sys, xml.etree.ElementTree as ET
for path in sys.argv[1:]:
    for r in ET.parse(path).getroot().iter("record"):
        row = r.find("row")
        pe = row.find("policy_evaluated")
        print(row.findtext("source_ip"), row.findtext("count"),
              "dkim=" + pe.findtext("dkim"), "spf=" + pe.findtext("spf"))
```

Save it as `dmarc_rows.py` and run `python3 dmarc_rows.py *.xml | sort`. The rows that matter are the ones where both DKIM and SPF show `fail`.

## Who is that server?

Look up the IP address:

```
dig +short -x 203.0.113.25
whois 203.0.113.25 | grep -i -E 'orgname|netname|descr'
```

The reverse lookup often names the company outright. Microsoft 365 servers come back with names ending in `outlook.com`, Google's in `google.com`. Then the address usually falls into one of four groups.

**Your own mail provider.** Mail sent through Microsoft 365 or Google Workspace should pass. If it doesn't, check that DKIM is switched on there, as the [DKIM](dkim.md) guide explains.

**A service you use.** Plenty of tools send mail as you without anyone thinking of them as email: newsletter tools and CRMs, invoicing software, the contact form on your website. Turn on DKIM for your domain in that service's settings, which normally means adding a CNAME or TXT record it gives you. Ask around before deciding a sender is unknown, because the accounts team may use a payroll tool nobody else has heard of.

**Forwarding.** A customer's mailbox forwards your message somewhere else, and SPF fails because the forwarding server isn't yours. DKIM usually survives forwarding, so these rows tend to show DKIM `pass` in `auth_results`, and there's nothing for you to fix.

**Someone pretending to be you.** An address on a home broadband range or a cheap server abroad, failing both checks, that nobody in the business recognises. Don't add it to SPF to make the report look tidier. This is the mail that quarantine and reject exist to stop.

## When can I move off p=none?

When a few weeks of reports show every sender you recognise passing DMARC, and the only failures left are forwarding or strangers. Then change the policy to `p=quarantine` as the [DMARC](dmarc.md) guide describes.

Reports don't stop after that. Keep reading them, at least monthly, because a new invoicing tool or a website rebuild can add a sender that fails. If the volume grows past what you want to read by hand, a DMARC reporting service will collect and summarise them for you.

To check a single message rather than a whole day's reports, the [WebHostGB guide to reading email headers](https://www.webhostgb.com/knowledgebase/how-to-read-email-headers-to-check-spf-dkim-and-dmarc/) shows where each check's result appears in a message's headers.

---

About WebHostGB: WebHostGB Limited is a UK-based hosting provider selling web hosting and domains plus business email, at https://www.webhostgb.com/. This guide is licensed under CC BY 4.0.
