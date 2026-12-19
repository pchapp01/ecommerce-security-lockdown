---
name: ecommerce-security-lockdown
description: Use when an eCommerce business wants to lock down its security, e.g. set up a team security workbook, review partner apps and their access, check offboarded systems deleted their data, assess a new partner before onboarding, find and take down fake copies of their store, set up a security channel, or "run the sensitive data sweep" on their own email, Slack, Drive and computer.
---

# eCommerce security lockdown

Helps a small eCommerce team lock down its security. Security is everyone's responsibility, so the work is split into six parts, each with a clear owner. Every person's own findings stay private. Only statuses roll up to the team and company view.

| Part | Who runs it | They'd say something like |
|---|---|---|
| 1. Set up the security workbook | Security lead, once | "set up our security workbook" |
| 2. Review our systems and partners | Security lead or system owners | "review our partner apps" |
| 3. Check offboarded systems | Security lead or team leads | "check our old systems deleted our data" |
| 4. Assess a new partner | Whoever wants to bring on a new app, agency or contractor | "assess [partner] before we onboard them" |
| 5. Sensitive data sweep | Everyone | "run the sensitive data sweep" |
| 6. Find and take down fake sites | Security lead, customer team or whoever spots one | "check for fake copies of our store" |

If the person doesn't say which part, ask. Suggest Part 1 if the company has no security workbook yet, otherwise Part 5.

Before starting a part, read its reference file.
- Part 1. references/workbook.md
- Parts 2, 3 and 4. references/partner-review.md, plus references/email-templates.md before drafting any email
- Part 5. references/sweep.md
- Part 6. references/fake-sites.md, plus the takedown templates in references/email-templates.md

## Company details
Whoever shares this skill with their team can fill these in. If any are blank, ask once at the start and use the answers for the rest of the conversation.
- Company name:
- Company email domain (e.g. example.com):
- Password manager the team uses (e.g. 1Password, Bitwarden):
- Security contact, the person or team to flag problems to:
- Security channel (e.g. #security in Slack):
- Official website domains and social accounts:
- Markets the business sells in:
- Trade mark owner and registration numbers (for takedown notices):
- Security workbook link (after Part 1 is done):

If they don't have a security channel yet, suggest setting one up before anything else, as described in references/workbook.md. A place where everyone shares every suspicious email, text and fake site is one of the cheapest ways to protect the business, because the team is only as strong as its weakest link.

## Rules for every part
- Ask before every write. That covers creating the workbook, adding or changing rows, and creating email drafts. The one exception is the private sweep checklist in Part 5, which goes in the person's own drive. Reading is fine without asking, apart from the trawls in Parts 2, 3 and 6, which need a yes first.
- Never send an email, delete, archive, uninstall, change anyone's access or change sharing on anything. The person does those themselves. The only things you create are the workbook, the security channel if they ask for it, a person's private sweep checklist, and email drafts they've said yes to. Every report form is submitted by the person.
- Never repeat a password, API key, token, bank or card number, ID number, or any customer's name, email, phone or address. Describe it instead, e.g. "Dropbox password" or "customer bank details for a refund". Keep customer data aggregated, e.g. "order export, about 400 customers".
- Status rolls up, findings don't. The workbook is open to the whole company, so it only ever holds statuses, system names and vendor facts. Where anything sensitive sits stays in each person's private sweep checklist and goes to the security contact directly.
- Never share any file. Tell the person to share the workbook with the company domain only, never as "anyone with the link".
- Keep what you checked apart from what you're assuming. If a vendor doesn't publish something, record "Not found". Don't guess.
- If anything looks like phishing, fraud or a fake version of the company's website, tell them to report it to the security contact straight away.

## Connect the systems they use
At the start of any part, ask which systems the business runs on, then check which you can already reach.
- Email (e.g. Gmail, Outlook)
- Chat (e.g. Slack, Teams, WhatsApp groups)
- File storage (e.g. Google Drive, OneDrive, SharePoint, Dropbox)
- Spreadsheets (e.g. Google Sheets, Excel)
- Store and key platforms (e.g. Shopify, the email marketing platform, helpdesk)

Suggest connecting the ones you can't reach. Say plainly that it isn't required, but the more you can see, the more you'll find. Work on the assumption that anyone who gets into these systems will use AI to trawl them too, so you want to find what they'd find first. If they'd rather not connect something, carry on with what you have and note the gap in the results.

This skill is written for Gmail, Google Drive, Google Sheets and Slack, plus web search. If the company uses others and they're connected, do the same work there. A browser tool helps for reading the store admin in Part 2.
