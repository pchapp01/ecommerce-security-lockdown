# eCommerce security lockdown

Helps an eCommerce team of any size lock down its security. Attackers look for the weakest system first, and once they're in, they can use AI to trawl everything they can reach. This helps you find what they would find first, and fix it.

Security is everyone's responsibility, so the work is split into a quick start and seven parts, each with a clear owner. Each person's own findings stay private. Only statuses roll up to the team and company view.

Made by Pete Chappell to help eCommerce businesses better protect company and customer data. **Pete can't see anything you type, or anything Claude finds.** The plugin is only a set of written instructions and sends nothing back. Claude does read what you choose to share with it, so it can do the work.

This is general information, not advice. See the disclaimer at the end.

## What it does

| Part | Who it's for | Ask Claude something like |
|---|---|---|
| Quick start | Owner or security lead | "where do we start" |
| Security workbook | Security lead | "build our security workbook" |
| Partner review | Security lead or system owners | "review our partner apps" |
| Offboarded systems | Security lead or team leads | "check our old systems deleted our data" |
| New partners | Whoever wants the new app, agency or contractor | "assess [partner] before we onboard them" |
| Sensitive data sweep | Everyone | "run the sensitive data sweep" |
| Fake sites | Security lead, customer team or whoever spots one | "check for fake copies of our store" |
| Suspected hack | Whoever notices it | "we think we've been hacked" |

- **Quick start.** About 35 minutes at any size, or a bit longer if you need to set up a password manager. Up to seven quick questions, one at a time with answers you can tap, then a short plan with your top three risks, who does what and what you can skip. If you're not sure whether something is set up, it plans as if it isn't and starts with a quick check. Then it locks your most important accounts, removes old access and agrees who to call if something goes wrong.
- **Security workbook.** For up to 5 people, one simple checklist sheet. For bigger teams, a Google Sheet or Excel workbook for the whole company, with a tab for each department and clear owners for every action, plus new partners and fake sites. Team progress totals itself on the first tab. A separate register, for team leads only, holds your systems, who has access to what, risk ratings and offboarded systems.
- **Partner review.** Lists the systems you use, starts with the riskiest, then checks each vendor's public security information: SOC 2 or ISO 27001, how long they keep your data, whether they delete on request, and any public breaches. It compares the access each app has with what it needs.
- **Offboarded systems.** Lists the systems you've stopped using and looks for written confirmation that each vendor deleted your data.
- **New partners.** Researches a new app, agency or contractor before anyone signs up, rates the risk and gives a recommendation.
- **Sensitive data sweep.** A quick pass of about 15 minutes per person, suited to their team, with a fuller one if you want it. Searches each person's email, chat, file storage and, with permission, folders on their computer for passwords, customer exports, payment details, staff ID and HR files, and anything shared with outsiders. It gives a risk-ranked list and a private checklist.
- **Fake sites.** Searches the web for lookalike stores, ads and social profiles using your brand, then helps you capture evidence and report each one in Australia, the UK, New Zealand and the US.
- **Suspected hack.** Step by step help for a bad link, a stolen login, an email, store or social account takeover, money sent to the wrong place, a leaked key, a lost device or ransomware, with who to call and report to. If you have cyber insurance, your insurer's plan leads and this fills the gaps.

It also has email templates for asking vendors for security information, cutting an app's access, requesting data deletion and questioning a new partner, plus takedown and copyright notices for fake stores.

## Works with

- **Google.** Gmail, Google Drive and Google Sheets.
- **Microsoft 365.** Outlook, OneDrive, SharePoint, Teams and Excel. For work accounts, a Microsoft admin has to approve the Microsoft 365 connector for your business once, and has to allow write actions before Claude can save files or email drafts. If they're off, you get the finished files to upload yourself.
- **Slack**, for chat.
- **Your store.** If your store's connector can list the store's apps, Claude reads the list and each app's access. If it can't, you give Claude browser access, a screenshot or a pasted list.

You can still use it with nothing connected. You'll get the plan, the steps and the checklists, and do the searching yourself.

## Your data

- **Reads.** The email, chat, file storage and spreadsheets you already use with Claude, your store's app list and each app's access, through your store connector or browser access if you give it, and the folders on your computer you choose to share, read-only. It asks before searching email or your store for systems, cancellations, fake site reports or signs of a hack.
- **Searches the web.** Vendors' public security pages, public certificate logs, website scan services, ad libraries and search engines, using your brand and vendor names, plus regulators' and government sites if you've been hacked. Your files and personal data are not sent in these searches.
- **Creates, only after you say yes.** The security workbook and register, rows in them, a security channel if you ask for one, email drafts, a weekly fake site search if you ask for one, and a private sweep checklist in the person's own drive.
- **Never.** It never sends an email, submits a report form, deletes, archives, removes apps, changes anyone's access or changes sharing. You do those yourself. It never repeats a password, key or customer's personal details back to you.
- **Keeps nothing.** Anything it finds stays in your own accounts. The company-wide workbook only ever holds company basics like your official websites, names, statuses, system names and reported fake sites. Access, 2FA gaps and risk ratings stay in the team leads' register. Neither says where sensitive data sits.
- **Your conversation holds what Claude read.** To find a password or customer export, Claude has to read it, so the text sits in your Claude conversation. Once you've cleaned up, delete the conversation and the private checklist, and empty your drive's trash. If the sweep found a possible breach, check with your security contact first.

## Good to know

- **Questions.** Claude asks one question at a time, on a card with answers you can tap or a box to type your own. If your version of Claude doesn't have cards, it asks in the chat with numbered options.
- **Approvals.** Claude may ask you to approve each change it makes. The plugin saves its work in as few steps as it can and tells you how many requests to expect. Read each one before you say yes.
- The times are a guide. They depend on how many systems you use and what turns up.
- The takedown and copyright notices are formal documents. If you're unsure about sending one, check with a lawyer first.
- Vendor certifications are recorded as each vendor's own claim unless they share the report itself.
- This helps you find and fix common gaps. It doesn't replace an audit by a security professional, or an incident response specialist or lawyer if you've been hacked.

## Disclaimer

This plugin gives general information to help eCommerce teams with everyday security. It isn't legal, insurance, financial or professional security advice, and using it doesn't make the publisher your adviser.

Laws, reporting deadlines, vendors and websites change, and Claude can make mistakes or miss things. Check anything important with a qualified professional, your insurer or the relevant authority before you rely on it. Don't let that hold up urgent steps, like calling your bank.

You're responsible for the decisions you make and the changes you carry out. The plugin is provided as is, without warranties of any kind. To the extent the law allows, the publisher isn't liable for any loss, damage, claim or cost that comes from using it or relying on it. Nothing here limits any right that can't be excluded by law.

## Licence

MIT
