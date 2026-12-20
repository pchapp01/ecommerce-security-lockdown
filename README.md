# eCommerce security lockdown

A free Claude plugin that helps a small eCommerce team lock down its security. Attackers look for the weakest system first, and once they're in, they can use AI to trawl everything they can reach. This plugin helps you find what they would find first, and fix it.

Security is everyone's responsibility, so the work is split into six parts, each with a clear owner. Each person's own findings stay private. Only statuses roll up to the team and company view.

## What it does

| Part | Who runs it | Ask Claude something like |
|---|---|---|
| 1. Set up a security workbook | Security lead, once | "set up our security workbook" |
| 2. Review your systems and partner apps | Security lead or system owners | "review our partner apps" |
| 3. Check offboarded systems deleted your data | Security lead or team leads | "check our old systems deleted our data" |
| 4. Assess a new partner before onboarding | Whoever wants the new app, agency or contractor | "assess [partner] before we onboard them" |
| 5. Sensitive data sweep | Everyone | "run the sensitive data sweep" |
| 6. Find and take down fake copies of your store | Security lead, customer team or whoever spots one | "check for fake copies of our store" |

1. **Security workbook.** A Google Sheet with a tab for each department and clear owners for every action, plus tabs for your systems, who has access to what, offboarded systems, new partners and fake sites. Team progress totals itself on a Start here tab. It can also help you set up a security channel where everyone shares anything suspicious.
2. **Partner review.** Finds the systems you use (from invoices and receipts in your email, the apps added to your store and any access list you keep), then checks each vendor's public security information: SOC 2 or ISO 27001, how long they keep your data, whether they delete on request, and any public breaches. It compares the access each app has with what it needs.
3. **Offboarded systems.** Lists the systems you've stopped using and looks for written confirmation that each vendor deleted your data.
4. **New partners.** Researches a new app, agency or contractor before anyone signs up, rates the risk and recommends go, go with conditions, or don't go.
5. **Sensitive data sweep.** Searches each person's email, chat, file storage and, with permission, their Desktop and Documents folders and the folder their browser saves files to for passwords, API keys, customer exports, payment details, staff ID and HR files, and anything shared with outsiders. It gives a risk-ranked list and a private checklist.
6. **Fake sites.** Searches the web for lookalike stores, ads and social profiles using your brand, then walks you through capturing evidence and reporting each one to search engines, ad platforms, registrars, hosts and government scam channels in Australia, the UK, New Zealand and the US.

The plugin includes email templates for asking vendors for security information, cutting an app's access, requesting data deletion, questioning a new partner and following up, plus takedown templates for registrars and hosts, a US DMCA notice and guidance on the Australian copyright notice.

## What it reads, creates and sends

This plugin is a set of instructions for Claude. It runs no code of its own, adds no software, and declares no MCP servers. It works through the connectors you have already connected to Claude.

- **Reads.** Your connected email, chat, file storage and spreadsheets, your store admin if you give Claude browser access, and the folders on your computer you choose to share, read-only. It asks before searching email or your store for systems, cancellations or fake site reports.
- **Searches the web.** Vendors' public security pages, certificate logs (crt.sh), urlscan.io, ad libraries and search engines, using your brand and vendor names. Your files and personal data are not sent in these searches.
- **Creates, only after you say yes.** The security workbook, rows in it, a security channel if you ask for one, and email drafts. The one exception is the private sweep checklist, which goes in the person's own drive. You share the workbook with your company yourself.
- **Never.** It never sends an email, submits a report form, deletes, archives, removes apps, changes anyone's access or changes sharing. You do those yourself. It never repeats a password, key or customer's personal details back to you. It describes them instead.
- **Keeps nothing.** Anything it finds stays in your own accounts. The shared workbook only ever holds statuses, system names and vendor facts, never where sensitive data sits.
- **Your conversation holds what Claude read.** To find a password or customer export, Claude has to read it, so the text sits in your Claude conversation even though Claude never repeats it back. Once you've cleaned up, delete the conversation, and delete the private checklist and empty your drive's trash.

## Getting started

1. Add the plugin to Claude.
2. Connect the systems your business runs on, such as Gmail, Google Drive, Google Sheets and Slack. Outlook, Teams, OneDrive and SharePoint work too. Nothing is required, but the more Claude can see, the more it finds.
3. Ask Claude to "set up our security workbook" if you're the security lead, or "run the sensitive data sweep" for your own accounts. The first time, Claude asks a few questions about your business, such as your email domain, password manager, security contact and official website domains.

If you use a copy of this repo rather than the directory version, you can fill in those company details at the top of `skills/ecommerce-security-lockdown/SKILL.md` so nobody on your team is asked.

## Good to know

- The takedown and copyright notices are formal documents. If you're unsure about sending one, check with a lawyer first.
- Vendor certifications are recorded as each vendor's own claim unless they share the report itself.
- This plugin helps you find and fix common gaps. It doesn't replace an audit by a security professional.

## Licence

MIT. See `LICENSE`.
