# eCommerce security lockdown

Helps a small eCommerce team lock down its security. Attackers look for the weakest system first, and once they're in, they can use AI to trawl everything they can reach. This helps you find what they would find first, and fix it.

Security is everyone's responsibility, so the work is split into six parts, each with a clear owner. Each person's own findings stay private. Only statuses roll up to the team and company view.

## What it does

| Part | Who it's for | Ask Claude something like |
|---|---|---|
| Security workbook | Security lead | "build our security workbook" |
| Partner review | Security lead or system owners | "review our partner apps" |
| Offboarded systems | Security lead or team leads | "check our old systems deleted our data" |
| New partners | Whoever wants the new app, agency or contractor | "assess [partner] before we onboard them" |
| Sensitive data sweep | Everyone | "run the sensitive data sweep" |
| Fake sites | Security lead, customer team or whoever spots one | "check for fake copies of our store" |

- **Security workbook.** A Google Sheet with a tab for each department and clear owners for every action, plus tabs for your systems, who has access to what, offboarded systems, new partners and fake sites. Team progress totals itself on the first tab.
- **Partner review.** Lists the systems you use, then checks each vendor's public security information: SOC 2 or ISO 27001, how long they keep your data, whether they delete on request, and any public breaches. It compares the access each app has with what it needs.
- **Offboarded systems.** Lists the systems you've stopped using and looks for written confirmation that each vendor deleted your data.
- **New partners.** Researches a new app, agency or contractor before anyone signs up, rates the risk and gives a recommendation.
- **Sensitive data sweep.** Searches each person's email, chat, file storage and, with permission, folders on their computer for passwords, customer exports, payment details, staff ID and HR files, and anything shared with outsiders. It gives a risk-ranked list and a private checklist.
- **Fake sites.** Searches the web for lookalike stores, ads and social profiles using your brand, then helps you capture evidence and report each one in Australia, the UK, New Zealand and the US.

It also has email templates for asking vendors for security information, cutting an app's access, requesting data deletion and questioning a new partner, plus takedown and copyright notices for fake stores.

## Your data

- **Reads.** The email, chat, file storage and spreadsheets you already use with Claude, your store admin if you give Claude browser access, and the folders on your computer you choose to share, read-only. It asks before searching email or your store for systems, cancellations or fake site reports.
- **Searches the web.** Vendors' public security pages, public certificate logs, website scan services, ad libraries and search engines, using your brand and vendor names. Your files and personal data are not sent in these searches.
- **Creates, only after you say yes.** The security workbook, rows in it, a security channel if you ask for one, and email drafts. The one exception is the private sweep checklist, which goes in the person's own drive.
- **Never.** It never sends an email, submits a report form, deletes, archives, removes apps, changes anyone's access or changes sharing. You do those yourself. It never repeats a password, key or customer's personal details back to you.
- **Keeps nothing.** Anything it finds stays in your own accounts. The shared workbook only ever holds statuses, system names and vendor facts, never where sensitive data sits.
- **Your conversation holds what Claude read.** To find a password or customer export, Claude has to read it, so the text sits in your Claude conversation. Once you've cleaned up, delete the conversation and the private checklist, and empty your drive's trash.

## Good to know

- The takedown and copyright notices are formal documents. If you're unsure about sending one, check with a lawyer first.
- Vendor certifications are recorded as each vendor's own claim unless they share the report itself.
- This helps you find and fix common gaps. It doesn't replace an audit by a security professional.

## Licence

MIT
