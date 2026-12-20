# Part 1. Set up the security workbook

The workbook is one Google Sheet where the whole company tracks the lockdown. Each department gets its own tab with explicit responsibilities. Each person's sweep checklist stays private, and only their status rolls up to their team's tab. The Start here tab then totals every team automatically.

So the cascade is
- personal sweep checklist (private, never shared)
- the person's status row on their team's tab
- the team's progress on the Start here tab, by formula

## Before building
Ask these together, in one message.
- Which departments the business has (e.g. Ecommerce, Marketing, Customer, Operations, Finance, Leadership) and who leads each one.
- Who's in each department, so each person gets a sweep status row. Names only.
- Whether they already keep an access register or list of systems. If so, get the link and read it.
- Whether to trawl for every system the business uses now (Part 2) to fill the Systems tab, or start with it empty.
- Whether they have a security channel. If not, see "Set up a security channel" below.

Then confirm you'll create "[Company] security workbook" in their own Drive. Build it once they say yes. You don't change its sharing. Once it's built, tell them to share it with the company domain only (in Google Sheets, Share, then General access, then their company), never as "anyone with the link".

## Set up a security channel
If they don't have one, suggest it before building the workbook.
- One open channel everyone in the company joins, e.g. #security or #cybersecurity in Slack, or a Teams channel.
- Offer to create it if you have a chat tool that can. Ask first. Otherwise give them the steps.
- Give them this pinned post to adjust and post themselves.

> This channel is for anything that looks off. Post every suspicious email, text, call, fake website, fake ad or strange login alert, even if you're not sure. Screenshot it, don't click it. If you've already clicked a link or entered details, tell [security contact] straight away and change your password. No blame. Every post helps someone else spot the next one.

## Tabs

### 1. Start here
- Two lines on why the workbook exists and who to ask (the security contact and the security channel).
- What to do
  1. Open your team's tab.
  2. Do the Step 1 actions and the Step 2 system checks that are yours.
  3. Run the sensitive data sweep (ask Claude to "run the sensitive data sweep") and set your Step 3 status.
  4. Check the Offboarded systems tab for your team's rows.
  5. Bringing on a new app, agency or contractor? Add it to the New partners tab first.
  6. Spotted a fake website, ad or profile? Post it in the security channel and add it to the Fake sites tab.
  7. Think we've been hacked? Tell the security contact straight away.
- Progress by team. Columns Team (linked to its tab) | Lead | Team actions done | Systems checked | People swept | High risk systems. Every cell after Lead is a formula counting from that team's tab, e.g. `=COUNTIF(Marketing!E12:E30,"Done")&" of "&COUNTA(Marketing!B12:B30)`. Work out the exact ranges from how you laid out each tab, and check every formula returns a value, not an error. Nobody fills this table in by hand.
- Risk key
  - High. Holds customer data at scale, can move money, or controls company logins or the website.
  - Medium. Holds business data, can spend ad money, or can post publicly as the brand.
  - Low. No customer data, can't spend money or post publicly.
- Status key. Not started, In progress, Done, Not needed.
- Links to the training, the security channel and any security policy they have.

### 2. One tab per department
Same sections and columns on every tab. Row numbers will differ where teams have extra actions or systems, so set each team's Start here formulas from its own tab.

- Title row "[DEPARTMENT] security actions" and one line on what to do.
- Step 1 Team actions. Columns # | Action | What to do | Who | Status | Notes. Who is Everyone, Team lead or System owners, so every action has a clear owner. Add 3 blank highlighted rows at the end for the team to add their own.
- Step 2 Systems your team owns. One row per system from the Systems tab where this team is the owner. Columns System | Owner | Access checked | Connected apps and keys checked | 2FA on for everyone | Risk | Status | Notes. Access checked means everyone listed still needs access, at the lowest level that works, and anyone who has left is removed. 2FA on for everyone means every user, not only the main login. Add 3 blank highlighted rows for systems that aren't listed yet.
- Step 3 Sensitive data sweep. One row per person, plus 2 blank highlighted rows for new starters, included in the Start here formula. Columns Name | Status | Date. People set their own row after running the sweep. Status and date only. No counts and no findings.

Use a dropdown for every Status column (the status key) and checkboxes for the check columns. Colour statuses (Done green, In progress amber, Not started grey) with "text is exactly" rules, not number rules, since a sheet converted from Excel can turn them into number rules that never match. Freeze the title rows.

After building, set one Step 1 status to Done and check the Start here row changes, then set it back.

Default Step 1 actions on every tab
| Action | What to do | Who |
|---|---|---|
| Complete the security training | Everyone does the team's security training. Anyone who doesn't pass gets a follow-up. | Everyone |
| Join the security channel | Join the security channel and post anything suspicious you see, every time. Phishing emails, odd texts, fake sites, strange login alerts. | Everyone |
| Run the sensitive data sweep | Ask Claude to "run the sensitive data sweep", clean up what it finds, then set your Step 3 status. | Everyone |
| Update your laptop and phone | Install all software updates and restart. | Everyone |
| Check your team's access | Check every row for your team on the Access tab. Remove anyone who's left and drop everyone else to the lowest level that works. | Team lead |
| Review the systems your team owns | Work through every row in Step 2. | System owners |
| Check offboarded systems deleted our data | Find your team's rows on the Offboarded systems tab and make sure each one has written confirmation. | Team lead |

Suggested extra actions by department. Add the ones that fit and let the lead edit them.
- Finance. Call the supplier or staff member back on a number you already have before changing any bank details. Confirm which bank accounts and cards are linked to payments.
- Customer team. Report fake stores and phishing that customers forward (Part 6). Delete old docs with shared logins. Never take card details over chat or email.
- Marketing. Review access to the email and SMS platform and the ad accounts. Delete giveaway and gifting address exports once they're used.
- Operations. Turn on 2FA for warehouse, 3PL and courier portals. Clear logins out of ops docs.
- Ecommerce. Review store apps and their access (Part 2). Check staff accounts and permissions in the store admin. Move shared logins to named accounts.
- Leadership. Make sure every system has an owner. Set the company's file sharing rule. Follow up anyone who hasn't done the training.

### 3. Systems
The register of every system and partner. One row each.
Columns System | What it's for | Owner team | Data it holds (Customer, Payment, Staff, Business, None) | Access it has | Access it needs | Security certification (SOC 2 Type II, ISO 27001, Other, None found, Asked) | Source | Data retention | Deletes on request (Yes, No, Not found) | Risk | Next step (Keep, Cut access, Ask vendor, Replace, Remove) | Email status (Not needed, Drafted, Sent, Replied) | Last reviewed

Part 2 fills this in. System owners keep their rows up to date.

### 4. Access
Who has access to what. One row per person per system, including agencies, contractors and freelancers.
Columns Person | Team | System | Level (Admin, Manager, User) | 2FA on | Still needed | Last checked

Keeping it up to date is everyone's responsibility. Enforcing it is each department lead's job. If they already have an access register, link to it here instead of copying it.

### 5. Offboarded systems
Systems, apps, agencies and contractors the business has stopped using.
Columns System | Owner team | Stopped using | Data it held | Account closed (Yes, No) | Deletion requested (date) | Deletion confirmed in writing (Yes, No) | Evidence (link to the email) | Notes

### 6. New partners
Anything new gets assessed here before onboarding (Part 4).
Columns Partner | Requested by | What for | Data and access it would get | Risk | Status (Not started, Waiting on vendor, Approved, Approved with conditions, Not approved) | Conditions | Decided by | Date

### 7. Fake sites
Every fake website, ad or profile, from the first report to takedown (Part 6).
Columns Domain or profile | Found how | Date found | Status (Live, Geo-blocked, Parked, Reported, Taken down) | Registrar | Host | Nameservers | Reported to (with reference numbers) | Last chased | Escalated | Date taken down | Notes

## After building
- Give the link and a short list of what's in it.
- Remind them to share it with the company domain only, as above.
- Suggest the lead posts the link in the security channel with one line asking each team to start on their tab.
- Remind them the workbook only ever holds statuses, system names and vendor facts, never where sensitive data sits.
- If they said yes to the trawl, move on to Part 2.
