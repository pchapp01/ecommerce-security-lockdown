# Part 1. Set up the security workbook

## Pick the size first
- 1 to 5 people. Make one private sheet, "[Company] security checklist", that only the owner can open. Tabs are Checklist (Action | Who | Status | Date), Systems, Access, Offboarded systems and Fake sites, with the same columns as below. Fill Checklist with the actions from their plan, the default Step 1 actions that apply and one sweep row per person. Leave out department tabs, progress formulas and the two-file split. Wherever these guides say workbook or register, use this sheet. Everyone else tells the owner when they've finished their sweep, and the owner sets the status.
- 6 people or more. Make the workbook and the register, as below.

## The two files
For 6 people or more, this part makes two spreadsheets. Google Sheets for a business on Google, or Excel files for one on Microsoft 365. This guide uses Google's names, and the microsoft guide says what changes.
- The security workbook, open to the whole company, where everyone tracks the lockdown.
- The systems and access register, open only to the security contact, leadership and team leads. It holds who has access to what, who has no 2FA, risk ratings and vendor gaps. In the wrong hands that's a map of the easiest way in, so it stays out of the workbook.

In the workbook, each department gets its own tab with explicit responsibilities. Each person's sweep checklist stays private, and only their status rolls up to their team's tab. The Start here tab then totals every team automatically.

So the cascade is
- personal sweep checklist (private, never shared)
- the person's status row on their team's tab
- the team's progress on the Start here tab, by formula

## Before building
Ask these one at a time, as cards where the answer can be picked and as a typed answer where it can't. Leave out anything they've already told you. For the departments, offer common ones to pick from and let them pick several. For yes or no questions, offer the choices as options.
- Which departments the business has (e.g. Ecommerce, Marketing, Customer, Operations, Finance, Leadership) and who leads each one.
- Who's in each department, so each person gets a sweep status row. Names only. If they have a list, they can paste it. If they don't, or there are more than about 50 people, ask for a rough headcount per department instead, leave that many blank rows, and let each lead add their own people. Don't hold the build up for names.
- Whether they already keep an access register or list of systems. If so, get the link and read it.
- Whether to trawl for every system the business uses now (Part 2) to fill the register, or start with it empty.
- Who should be able to open the register. Suggest the security contact, leadership and team leads.
- Whether they have a security channel. If not, offer to set one up at the same time (see below).

Then confirm in one message everything you'll make, and how many approval requests to expect. Say you'll create "[Company] security workbook" and "[Company] systems and access register" in their own Drive. Build them after that one yes. You don't change their sharing. Once they're built, tell them to share the register with the named people only, with General access left on Restricted, and the workbook with the company domain only (in Google Sheets, Share, then General access, then their company. For Excel, see the microsoft guide), never as "anyone with the link". Set the company's role to Editor, not Viewer, so people can update their own rows, and suggest they protect the Start here tab so nobody overwrites the formulas.

## Set up a security channel
If they don't have one, suggest it alongside the workbook.
- One open channel everyone in the company joins, e.g. #security or #cybersecurity in Slack, or a Teams channel.
- Offer to create it if you have a chat tool that can. Otherwise give them the steps.
- Give them this pinned post to adjust and post themselves.

> This channel is for anything that looks off. Post every suspicious email, text, call, fake website, fake ad or strange login alert, even if you're not sure. Screenshot it, don't click it. If you've already clicked a link or entered details, tell [security contact] straight away and change your password. No blame. Every post helps someone else spot the next one.

## If they already have a workbook from an earlier version
Earlier versions kept the Systems, Access and Offboarded systems tabs, and the 2FA and risk columns, in the company-wide workbook. If you see them there, explain why they're better kept apart and offer to copy them into a new register. You don't delete anything. Once they've checked the copy, they delete those tabs and columns themselves. Tell them anyone who can edit the workbook can still see the old tabs in its version history, so the cleanest fix is a new workbook with the statuses copied across, and the old one restricted or deleted.

## Build each file in one go
Every change you save can mean another approval request, so finish each file before it reaches their drive. Use the first of these you can.
1. Make the whole spreadsheet file yourself, with every tab, formula, dropdown and colour in it, then save it to their drive as a Google Sheet, or an Excel file on Microsoft 365, in one step. That's one request per file.
2. If you can't make files, create the sheet, then send everything in as few large updates as the spreadsheet tool allows. Add all the tabs in one update, then all the text, formulas, dropdowns and colours together. Aim for 3 requests per file, never one per tab or cell.
3. If you can't write to their drive at all, give them the finished file to add to it themselves.

If you're making the register and Part 2 is next, do the research first and build the register with the results already in it.

## Workbook tabs (whole company)

### 1. Start here
- Two lines on why the workbook exists and who to ask (the security contact and the security channel).
- Company basics. Company name, email domain, security contact, security channel, the password manager the team uses, official websites and social accounts, markets, and trade mark owner and registration numbers. Every person's Claude reads these from here, so nobody gets asked twice. Leave out the insurer and policy number, and anything about what isn't in place yet. Those go at the top of the register's Systems tab.
- What to do
  1. Open your team's tab.
  2. Do the Step 1 actions that are yours. System owners, do your Step 2 checks too.
  3. Run the sensitive data sweep (ask Claude to "run the sensitive data sweep") and set your Step 3 status.
  4. Team leads, check your team's rows in the systems and access register.
  5. Bringing on a new app, agency or contractor? Add it to the New partners tab first.
  6. Spotted a fake website, ad or profile? Post it in the security channel and add it to the Fake sites tab.
  7. Think we've been hacked? Call the security contact straight away, then ask Claude "we think we've been hacked" for the steps.
- Progress by team. Columns Team (linked to its tab) | Lead | Team actions done | Systems checked | People swept. Every cell after Lead is a spreadsheet formula counting from that team's tab, shown as done of total, e.g. 3 of 7. Join two counts with the word of between them. The first uses COUNTIF to count the step's Status cells that say Done. The second uses COUNTIFS to count the rows where the action, system or name isn't blank and Status isn't Not needed. For a Step 1 that runs from row 12 to row 21 on the Marketing tab, that's Status in E12 to E21 and Action in B12 to B21. Each range covers only its own step, from the first row under the headings to the last blank row. If it runs into the next step, the total is wrong but still looks right. The columns differ by step. Step 1 counts Status in E against Action in B, Step 2 counts Status in C against System in A, and Step 3 counts Status in B against Name in A. Put single quotes around any tab name with a space, or the formula shows an error. Work out the exact ranges from how you laid out each tab, then check every total against a count of the rows, not only that it shows no error. Nobody fills this table in by hand.
- Status key. Not started, In progress, Done, Not needed.
- Links to the training, the security channel and any security policy they have.

### 2. One tab per department
Same sections and columns on every tab. Row numbers will differ where teams have extra actions or systems, so set each team's Start here formulas from its own tab.

- Title row "[DEPARTMENT] security actions" and one line on what to do.
- Step 1 Team actions. Columns # | Action | What to do | Who | Status | Notes. Who is Everyone, Team lead or System owners, so every action has a clear owner. The team lead sets an Everyone action to Done once the whole team has done it. Add 3 blank highlighted rows at the end for the team to add their own.
- Step 2 Systems your team owns. One row per system in the register where this team is the owner. Columns System | Owner | Status | Date. Status is Done once access, connected apps and keys, and 2FA have all been checked. What was found goes in the register, never here. Add 3 blank highlighted rows for systems that aren't listed yet.
- Step 3 Sensitive data sweep. One row per person, plus 2 blank highlighted rows for new starters, included in the Start here formula. For more rows in any step, insert them above the last blank row so the formula picks them up. Columns Name | Status | Date. People set their own row after running the sweep. Status and date only. No counts and no findings.

Use a dropdown for every Status column (the status key). Colour statuses (Done green, In progress amber, Not started grey) with a formula rule that compares the Status cell with the exact word, not a plain cell value rule, since a sheet converted from Excel can turn those into number rules that never match. Freeze the title rows.

Check the formulas before you save. Use the same first and last row in both halves of each one. If you can work out formulas in your own copy, set one status to Done in each step there, check the right Start here number changes, then set them back. After saving, read the Start here tab once. Every total should show 0 of the number of rows you put in that step. Fix anything wrong in one change.

Default Step 1 actions on every tab
| Action | What to do | Who |
|---|---|---|
| Complete the security training | Everyone does the team's security training. Anyone who doesn't pass gets a follow-up. | Everyone |
| Join the security channel | Join the security channel and post anything suspicious you see, every time. Phishing emails, odd texts, fake sites, strange login alerts. | Everyone |
| Run the sensitive data sweep | Ask Claude to "run the sensitive data sweep", clean up what it finds, then set your Step 3 status. | Everyone |
| Update your laptop and phone | Apply all software updates and restart. | Everyone |
| Check your team's access | Check every row for your team on the register's Access tab. For anyone who's left or has more access than they need, ask that system's admin to suspend them or lower their level in the system itself. Keep at least two admins on every key system. Update the row once the admin confirms it's done, and don't delete it before then. | Team lead |
| Review the systems your team owns | Check access, connected apps and keys, and 2FA for each system. Record what you find in the register, or tell your team lead if you can't open it, then set the Step 2 status here. | System owners |
| Check offboarded systems deleted our data | Find your team's rows on the register's Offboarded systems tab and make sure each one has written confirmation. | Team lead |

Suggested extra actions by department. Add the ones that fit and let the lead edit them.
- Finance. Call the supplier or staff member back on a number you already have before changing any bank details. Confirm which bank accounts and cards are linked to payments.
- Customer team. Report fake stores and phishing that customers forward (Part 6). Delete old docs with shared logins. Never take card details over chat or email.
- Marketing. Review access to the email and SMS platform and the ad accounts. Delete giveaway and gifting address exports once they're used.
- Operations. Turn on 2FA for warehouse, 3PL and courier portals. Clear logins out of ops docs.
- Ecommerce. Review store apps and their access (Part 2). Check staff accounts and permissions in the store admin. Move shared logins to named accounts.
- Leadership. Make sure every system has an owner. Agree who does what if you're hacked (Part 7), and keep the security contact's, bank's and cyber insurer's phone numbers somewhere that isn't email or chat. If you have cyber insurance, read what the policy needs you to do and ask the insurer for their incident plan now. Set the company's file sharing rule. Follow up anyone who hasn't done the training.

### 3. New partners
Anyone can ask for something new here. It gets assessed before onboarding (Part 4). The assessment itself goes in the register. Whoever decides tells the person who asked about any conditions.
Columns Partner | Requested by | What for | Status (Not started, Waiting on vendor, Waiting on decision, Approved, Approved with conditions, Not approved) | Decided by | Date

### 4. Fake sites
Every fake website, ad or profile, from the first report to takedown (Part 6).
Columns Domain or profile | Found how | Date found | Status (Live, Geo-blocked, Parked, Reported, Taken down) | Registrar | Host | Nameservers | Reported to (with reference numbers) | Last chased | Escalated | Date taken down | Notes

## Register tabs (security contact, leadership and team leads)

### 1. Systems
The register of every system and partner. One row each.
Columns System | What it's for | Owner team | Data it holds (Customer, Payment, Staff, Business, None) | Access it has | Access it needs | Security certification (SOC 2 Type II, ISO 27001, Other, None found, Asked) | Source | Data retention | Deletes on request (Yes, No, Not found) | Breaches in last two years | Access checked | Connected apps and keys checked | 2FA on for everyone | Risk | Next step (Keep, Cut access, Ask vendor, Replace, Remove) | Email status (Not needed, Drafted, Sent, Replied) | Email date | Last reviewed

Access checked means everyone listed still needs access, at the lowest level that works, and anyone who has left can no longer get in. 2FA on for everyone means every user, not only the main login. Use checkboxes for the three check columns.

Put the risk key at the top of this tab.
- High. Holds customer data at scale, can move money, or controls company logins or the website.
- Medium. Holds business data, can spend ad money, or can post publicly as the brand.
- Low. No customer data, can't spend money or post publicly.

Part 2 fills this in. System owners keep their rows up to date, through their team lead if they can't open the register.

### 2. Access
Who has access to what. One row per person per system, including agencies, contractors and freelancers.
Columns Person | Team | System | Level (Admin, Manager, User) | 2FA on | Still needed | Last checked

Everyone tells their team lead when someone joins, leaves or changes role. Keeping the rows up to date is each team lead's job. If they already have an access register, link to it here instead of copying it.

### 3. Offboarded systems
Systems, apps, agencies and contractors the business has stopped using.
Columns System | Owner team | Stopped using | Data it held | Account closed (Yes, No) | Deletion requested (date) | Deletion confirmed in writing (Yes, No) | Evidence (link to the email) | Email status | Email date | Notes

### 4. Partner assessments
The detail behind each row on the workbook's New partners tab.
Columns Partner | Data and access it would get | Risk | Conditions | Email status | Email date | Assessed by | Date

## After building
- Give both links and a short list of what's in each.
- Remind them how to share each one, as above. Suggest they check the register's sharing again whenever a team lead changes.
- Write the lead one short message to post in the security channel, with the workbook link, not the register link, the finish date and one line asking every team to start on their tab now. Teams work at the same time, not one after another.
- Remind them the workbook only ever holds the company basics, names, statuses, system names and reported fake sites. Where sensitive data sits goes in neither file.
- Tell them each person runs the sweep from their own Claude, with this plugin turned on and their own accounts connected. The lead can show anyone who doesn't have it yet. Anyone without it does the manual checklist from the sweep guide, so offer to write that out for the lead to share.
- If they said yes to the trawl and it isn't done yet, move on to Part 2.
