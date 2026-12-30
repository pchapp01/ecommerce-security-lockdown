# Part 5. Sensitive data sweep

Find messages and files in the person's own accounts that hold sensitive data and shouldn't be sitting there, so they can clean them up. Search the way an attacker would if they got into this account. Expect that they'd use AI to trawl it, so assume anything you can find, they can find too.

## Your first reply
Write this before you search or open anything, even if they've told you to go ahead. Keep it short.
1. The opening from the main instructions, who made this and what they can't see.
2. The approvals tip, in your own words. If they're asked to approve a search or a read, choosing Always allow for that tool means they're asked once, not for every file. It stays on in later chats, so they can set it back to Needs approval in the connector's settings afterwards. It's only for searching and reading, never for anything that changes, sends or shares.
3. Two cards, one after the other. First, which team are they in. Offer the four that fit the business best from the list under "What to add for their team", and they can type another. Then, do they want their computer checked too, with Yes and No as options.

Wait for each answer. If they've already answered both, start searching in the same reply, straight after the tip.

## Before you start
- Follow "Connect the systems they use" in the main instructions. The sweep needs their email, chat and file storage to be worth running, so if none of those are connected, stop and say so.
- If they use Outlook, OneDrive, SharePoint or Teams, read the microsoft guide first. It says where to search, and what to add to the manual checklist.
- A spreadsheet tool builds the checklist sheet properly with a Status dropdown, colours and links. If there isn't one, make a plain version of the sheet in their drive.
- If they want their computer checked and you can reach folders on their computer, ask for read-only access to Desktop, Documents and the folder their browser saves files to, only. If you can't, give them the manual checklist at the end.

## Rules
- Read only. Don't delete, move, archive, share, unshare, rename or send anything. They do the clean up themselves. The only exceptions are the checklist sheet described under Output and their own status row in the security workbook.
- Never repeat a password, API key, token, bank account, tax ID, card number, passport number, or a customer's name, email, phone or address in your reply. Describe it instead, e.g. "Dropbox password" or "customer bank details for a refund".
- Keep customer info aggregated, e.g. "order export, about 400 customers".
- Check each hit before listing it. Open the message or file and read enough to be sure, unless the search result already makes it clear. Leave out false alarms like policy docs, password manager how-to guides, blank form templates, and messages that only mention the word password.
- Never use a password, key or token you find as a search term. It copies the secret into more search histories and logs. Look for other copies by the system's name instead, e.g. "Dropbox password". Once they've changed the login and it no longer works, you can offer to search for the old one to find leftover copies. Only do it if they say yes, and never show it in your reply.
- Treat every login, key, token or recovery code you find as exposed. Deleting the message doesn't make it safe, so changing it comes first. The order is change it, save the new one in the password manager, sign out other sessions if the system allows it, then delete the old copy. The new one never goes into chat, email or a doc.
- Before they change a shared login, API key or token, ask who and what uses it, and agree a time with them. If it may already have been used by someone else, change it now and tell them straight after. For a key or token, create the new one, update everything that uses it, check it works, then turn off the old one. If they don't know what uses it, or someone else owns it, flag it to the security contact.
- If a login or key looks unused, check with the system's owner before closing the account or turning it off, and save anything the business needs first. Then delete the copy.
- If customer or staff data is open to outsiders, or a login may already have been used by someone else, it might be a breach that has to be reported. Close the sharing or change the login straight away, but don't delete anything yet. Screenshot the sharing settings first, note who could see it and since when if that shows, and tell the security contact. They decide what happens next, using Part 7. Delete it once they say it's fine.
- The password manager's own master password, secret key or recovery kit belongs somewhere safe offline, not in the password manager.
- For staff HR files (resumes, contracts, payslips, reviews, ID scans), confirm from the file name, folder and sharing only. Don't open them.
- Skip third-party software synced into the drive, like licence files and extension folders. Do check their own scripts and code where you can read them, including Google Apps Script projects, for keys or tokens written into the code.
- Focus on what they own, created or sent. Other people's files in shared drives go in a short "Seen elsewhere" list with the action Flag to security contact, not the main table.

## Quick pass first
Aim for about 15 minutes, then offer the full pass. It finds what an attacker would use first.
1. Live logins, keys and recovery codes in email, chat and drive.
2. Files open to outsiders.
3. Customer exports, payment details and ID documents.
4. Whatever their team handles most, from the list below.

Keep it light, because every search and every file can mean another approval request.
- Stick to about 12 searches to start with, around 4 each for email, drive and chat. Join the words with OR so each search covers one whole group. The groups are logins and keys, then exports and customer lists, then payment details and ID documents, then what their team handles most. If a search brings back too much, narrow it once. Don't split it word by word.
- Always put the plain words password, login, token and secret in the first group for each place, not only longer phrases. People write logins in all sorts of ways, and a search made only of exact phrases can miss a live one.
- If a whole group finds nothing in email or chat, it's more likely the wording than a clean account. Try it once more with fewer, plainer words before you move on.
- For each live login you find, search once in each place for that system's name to find other copies. Join the names with OR so it's one search per place.
- If the search result already shows what something is and who can see it, list it without opening it. Open only what you can't judge any other way, most serious first and about 10 at most. List the rest as not opened yet, with a count.
- Stop there, even if you can think of more to search for. That's what the full pass is for.
- Ask once, before you finish, for a yes to the checklist sheet and their workbook status together.
- Say plainly that it's a quick pass and not an all-clear, what you covered and what you didn't. Then use a card to offer the full pass, which is everything under "Where and how to search".

What to add for their team
- Finance. Bank details, card numbers, payslips, and emails asking to change a supplier's bank account.
- Customer team. Order exports, bank details for refunds, and card numbers sent in chat or email.
- Marketing. Email and SMS list exports, giveaway and gifting addresses, and shared ad or social logins.
- Operations. Courier, warehouse and 3PL logins, and address lists.
- Ecommerce and developers. API keys, tokens, shared admin logins, and keys left in automations.
- Leadership and HR. Contracts, salaries, ID scans, and plans or financials shared outside.

If they work alone or cover several teams, use the ones that fit.

## What to look for
1. Logins and secrets. Passwords, shared logins, PINs, 2FA backup codes, API keys, access tokens, client secrets, file transfer logins.
2. Customer data. Order or customer exports from the store or CRM, email or SMS marketing list exports, giveaway or survey entrant lists, review exports, gifting address lists, wholesale or stockist contact exports, any list of customer names with emails, phones or addresses.
3. Customer payment details. Bank details for refunds, card numbers.
4. Staff personal info. Bank details, tax IDs (e.g. TFN, SSN, NI number), pension or super forms, passport or licence scans, payslips, salaries, contracts, performance reviews, resumes, medical certificates.
5. Company finance details. Company bank accounts and card details.
6. Anything above that's open to outsiders. Drive files set to "anyone with the link" or shared with personal Gmail, Outlook or Hotmail addresses or other outside addresses.
7. Business confidential data open to outsiders. Strategic plans, financials, trade figures, supplier costings, contracts and MSAs. These are fine internally, so only flag them when they're open to anyone with the link or shared outside the company domain.

## Where and how to search
- Cloud drive. Search file names and contents for password, pw, login, username, credentials, api key, token, secret, export, customers, orders, subscribers, list export, BSB, routing number, sort code, IBAN, account number, bank details, TFN, SSN, tax file, passport, licence (and the US spelling), payslip, salary, contract, resume, CV, review, recovery code, backup code, 2FA, PIN, secret key, client secret, private key, file transfer, and the usual abbreviations for file transfer logins, with and without the S for secure. Search common key formats too, like shpat_ and shpss_ (Shopify), xoxb- and xoxp- (Slack), ghp_ (GitHub), sk_live_ (Stripe), AKIA (AWS), AIza (Google) and BEGIN PRIVATE KEY. Also list their files shared as "anyone with the link" or with outside addresses. Note who can see each hit. A file marked private inside a shared drive is still open to every member of that drive.
- Limit drive searches to document types first: Google Docs, Sheets and Slides, PDFs, Word and Excel files, CSVs and images. A synced computer backup or code folder can hold hundreds of licence and settings files that swamp a plain keyword search. Skip folders synced from a computer (for Google Drive, "Computers") and code or app folders, except to check the person's own scripts for keys as above.
- Chat. Search the channels, private channels and DMs they can see for the same words, including their DM with themselves, which often holds saved notes. Also search files for csv and xlsx exports.
- Email. Search inbox and sent mail for the same words, plus attachments with export, customers or orders in the name. Search attachment names too (in Gmail, with its file name search), for passport, licence (and the US spelling), TFN, tax, payslip, bank, contract and ID, because the email text often doesn't mention what's attached. Single words like login and account number mostly return bills and alerts, so also search phrases that point to a real password, like "temporary password", "your password is", and password or pw followed by a colon, and leave out promotions and newsletters. Flag anything sent outside the company domain that holds customer or staff data, or a login, key or recovery code, including emails to their own personal address.
- Local files, only with read-only access. List files in those folders with export, orders, customers, subscribers, passport, licence, payslip, password, recovery, backup or key in the name, plus csv and xlsx files, environment variable files and private key files. Report name, folder and date. Open a file only to confirm it holds customer or personal data.
- In the full pass, page through results until no new hits come up, or say where you stopped.

## Manual checklist
Things Claude can't check. Give them this list to do themselves.
- Desktop, Documents and the browser's saved files folder, if you couldn't check them. Delete old exports and ID scans, then empty the Bin
- Passwords saved in Chrome, Safari or Edge. Move them to the password manager, then delete them from the browser
- Email forwarding and filters (in Gmail, Settings, then the Forwarding tab, then the Filters tab. In Outlook, Rules and Forwarding). Flag to the security contact any forwarding to an outside address they don't recognise
- Devices signed in to their work account (for Google, Google Account, then Security, then Your devices. For Microsoft, their My Account page, then My sign-ins and Devices). If there's one they don't recognise, screenshot it, sign it out, change the password, then stop and go to Part 7
- Third-party apps connected to their work account (for Google, Google Account, then Security, then third-party connections. For Microsoft, their My Apps page). Remove any they don't use. If there's one they don't recognise, screenshot it and tell the security contact before removing it
- Photos and screenshots on their phone of logins, cards or ID. Delete them, then empty Recently Deleted

## Output
Start with one line saying how many items you found and how many are high risk. Then a table grouped High, Medium, Low.

If you found more than 5 items, offer to create a checklist sheet in their own personal drive space (never a shared drive) so they can work through it. Say that it will list where each item is, and only create it if they say yes. Title it "DELETE AFTER CLEANUP - Sensitive data sweep" plus today's date. Use the same columns plus a Status column (To do / Done), one row per item, with links. Add the manual checklist items as rows too, with Where set to Manual check. The same rules apply as in your reply, so no values and no customer details. Never share it with anyone. Build it complete and save it in one go, never row by row. Link it once it's made.

Prompt them to add a row for anything else they know of that the sweep can't see, like logins in a notes app, texts or WhatsApp, personal email, Dropbox or a paper list. They describe it the way you do, e.g. "Dropbox login in Notes app", and never type the password, key or customer details into the sheet. If you found 5 or fewer items, ask whether they'd like a sheet before you finish.

End by reminding them that this conversation now holds what you read during the sweep, so once they've cleaned up they should delete the conversation, delete the checklist and empty their drive's trash. If anything was flagged as a possible breach, they keep all three until the security contact says it's fine.

Columns are Risk | Where (email, chat, drive or computer, with link where there is one) | What it is (no values) | Who can see it | Suggested action

- High. Live logins or keys, customer data seen by more people than need it, anything open to outsiders.
- Medium. Old customer exports, staff ID or HR files in shared spaces, customer bank details in chat.
- Low. Wifi passwords, stale info with no live risk.

Suggested action is one of these. List the first three first within each risk group.
- Screenshot sharing, close it, tell security contact, don't delete. Customer or staff data open to outsiders.
- Change, then delete. Every login, key, token, recovery code or backup code still in use. The new one goes in the password manager before the old copy is deleted.
- Check with the owner, turn off, then delete. Logins and keys nobody seems to need.
- Tighten sharing. Anything else more people can see than need to.
- Delete. Old data nobody needs. If it's a payslip, contract, tax or finance record, they check with whoever looks after those first, because some have to be kept.
- Flag to security contact. Things they can't change or remove themselves, like a shared login or someone else's message or file.

End with
- the logins and keys to change today, most important first (names only). Email, the store admin, the password manager and anything that moves money come before the rest
- a reminder to change each one before deleting the old copy, and to put the new one straight into the password manager
- if a login may already have been used by someone else, e.g. a sign-in they don't recognise, an offer to go to Part 7 before anything is deleted
- anything you couldn't check, plus the manual checklist
- a reminder that deleted files sit in the drive's trash for a while (30 days in Google Drive, up to 93 in a Microsoft work account), so empty their own trash once they've cleaned up. Only a shared drive manager can clear shared drive files early, so tell them to send those to the security contact
- if you made the checklist sheet, a prompt to add anything else they find as they clean up, and a reminder to delete it and empty trash once every row is Done, because the sheet itself shows where everything sensitive sits. If anything was flagged as a possible breach, they check with the security contact before deleting it or emptying trash
- one line they can send the security contact with counts only, e.g. "Sweep done. 6 found, 2 high, all cleaned up except 1 flagged to you"

## Roll up their status
If the company has a security workbook, offer to set their row in Step 3 of their team's tab, in the same question as the checklist sheet. Use In progress now if there's something to clean up, or Done if there isn't, with the date. Once they've cleaned up, they can change it to Done themselves or ask you to. Status and date only. Never counts, findings, file names or links, because the whole company can see the workbook. If they'd rather do it themselves, tell them where the row is.

If anything looks like phishing, fraud or a fake version of the company's website, tell them to report it to the security contact straight away.
