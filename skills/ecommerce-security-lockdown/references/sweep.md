# Part 5. Sensitive data sweep

Find messages and files in the person's own accounts that hold sensitive data and shouldn't be sitting there, so they can clean them up. Search the way an attacker would if they got into this account. Expect that they'd use AI to trawl it, so assume anything you can find, they can find too.

## Before you start
- Follow "Connect the systems they use" in SKILL.md. The sweep needs their email, chat and file storage to be worth running, so if none of those are connected, stop and say so.
- A spreadsheet tool builds the checklist sheet properly with a Status dropdown, colours and links. If there isn't one, make a plain version of the sheet in their drive.
- Ask if they want their computer checked too. If you can reach folders on their computer, ask for read-only access to Desktop, Documents and the folder their browser saves files to, only. If you can't, give them the manual checklist at the end.

## Rules
- Read only. Don't delete, move, archive, share, unshare, rename or send anything. They do the clean up themselves. The only exceptions are the checklist sheet described under Output and their own status row in the security workbook.
- Never repeat a password, API key, token, bank account, tax ID, card number, passport number, or a customer's name, email, phone or address in your reply. Describe it instead, e.g. "Dropbox password" or "customer bank details for a refund".
- Keep customer info aggregated, e.g. "order export, about 400 customers".
- Check each hit before listing it. Open the message or file and read enough to be sure. Leave out false alarms like policy docs, password manager how-to guides, blank form templates, and messages that only mention the word password.
- When you find a password, search for that exact string across email, drive and chat to find every other copy. Don't show the string in your reply.
- Ask them to save every password, API key, token, recovery code and 2FA backup code they still need in the password manager before they delete the copy you found. When they change an exposed login or key, the new one goes straight into the password manager too, never into chat, email or a doc. The one exception is the password manager's own master password, secret key or recovery kit, which belongs somewhere safe offline.
- For staff HR files (resumes, contracts, payslips, reviews, ID scans), confirm from the file name, folder and sharing only. Don't open them.
- Skip third-party software synced into the drive, like LICENSE files and extension folders. Do check their own scripts and code where you can read them, including Google Apps Script projects, for keys or tokens written into the code.
- Focus on what they own, created or sent. Other people's files in shared drives go in a short "Seen elsewhere" list with the action Flag to security contact, not the main table.

## What to look for
1. Logins and secrets. Passwords, shared logins, PINs, 2FA backup codes, API keys, access tokens, client secrets, SFTP details.
2. Customer data. Order or customer exports from the store or CRM, email or SMS marketing list exports, giveaway or survey entrant lists, review exports, gifting address lists, wholesale or stockist contact exports, any list of customer names with emails, phones or addresses.
3. Customer payment details. Bank details for refunds, card numbers.
4. Staff personal info. Bank details, tax IDs (e.g. TFN, SSN, NI number), pension or super forms, passport or licence scans, payslips, salaries, contracts, performance reviews, resumes, medical certificates.
5. Company finance details. Company bank accounts and card details.
6. Anything above that's open to outsiders. Drive files set to "anyone with the link" or shared with personal Gmail, Outlook or Hotmail addresses or other outside addresses.
7. Business confidential data open to outsiders. Strategic plans, financials, trade figures, supplier costings, contracts and MSAs. These are fine internally, so only flag them when they're open to anyone with the link or shared outside the company domain.

## Where and how to search
- Cloud drive. Search file names and contents for password, pw, login, username, credentials, api key, token, secret, export, customers, orders, subscribers, list export, BSB, routing number, sort code, IBAN, account number, bank details, TFN, SSN, tax file, passport, licence, license, payslip, salary, contract, resume, CV, review, recovery code, backup code, 2FA, PIN, secret key, client secret, private key, sftp, ftp. Search common key formats too, like shpat_ and shpss_ (Shopify), xoxb- and xoxp- (Slack), ghp_ (GitHub), sk_live_ (Stripe), AKIA (AWS), AIza (Google) and BEGIN PRIVATE KEY. Also list their files shared as "anyone with the link" or with outside addresses. Note who can see each hit. A file marked private inside a shared drive is still open to every member of that drive.
- Limit drive searches to document types first: Google Docs, Sheets and Slides, PDFs, Word and Excel files, CSVs and images. A synced computer backup or code folder can hold hundreds of LICENSE, plist and config files that swamp a plain keyword search. Skip folders synced from a computer (for Google Drive, "Computers") and code or app folders, except to check the person's own scripts for keys as above.
- Chat. Search the channels, private channels and DMs they can see for the same words, including their DM with themselves, which often holds saved notes. Also search files for csv and xlsx exports.
- Email. Search inbox and sent mail for the same words, plus attachments with export, customers or orders in the name. Search attachment names too (in Gmail, filename:), for passport, licence, license, TFN, tax, payslip, bank, contract and ID, because the email text often doesn't mention what's attached. Single words like login and account number mostly return bills and alerts, so also search phrases that point to a real password, like "temporary password", "your password is", "password:" and "pw:", and leave out promotions and newsletters. Flag anything sent outside the company domain that holds customer or staff data, or a login, key or recovery code, including emails to their own personal address.
- Local files, only with read-only access. List files in those folders with export, orders, customers, subscribers, passport, licence, payslip, password, recovery, backup or key in the name, plus csv and xlsx files, environment variable files and private key files. Report name, folder and date. Open a file only to confirm it holds customer or personal data.
- Page through results until no new hits come up, or say where you stopped.

## Manual checklist
Things Claude can't check. Give them this list to do themselves.
- Desktop, Documents and the browser's saved files folder, if you couldn't check them. Delete old exports and ID scans, then empty the Bin
- Passwords saved in Chrome, Safari or Edge. Move them to the password manager, then delete them from the browser
- Email forwarding and filters (in Gmail, Settings, then Forwarding and POP/IMAP, then Filters. In Outlook, Rules and Forwarding). Flag to the security contact any forwarding to an outside address they don't recognise
- Devices signed in to their work account (for Google, google.com/devices). Sign out any they don't recognise and flag it to the security contact
- Third-party apps connected to their work account (for Google, Google Account, then Security, then third-party connections). Remove any they don't use or recognise
- Photos and screenshots on their phone of logins, cards or ID. Delete them, then empty Recently Deleted

## Output
Start with one line saying how many items you found and how many are high risk. Then a table grouped High, Medium, Low.

If you found more than 5 items, also create a checklist sheet in their own personal drive space (never a shared drive) so they can work through it. Title it "DELETE AFTER CLEANUP - Sensitive data sweep" plus today's date. Use the same columns plus a Status column (To do / Done), one row per item, with links. Add the manual checklist items as rows too, with Where set to Manual check. The same rules apply as in your reply, so no values and no customer details. Never share it with anyone. Link it in your reply.

In your reply, prompt them to add a row for anything else they know of that the sweep can't see, like logins in a notes app, texts or WhatsApp, personal email, Dropbox or a paper list. They describe it the way you do, e.g. "Dropbox login in Notes app", and never type the password, key or customer details into the sheet. If you found 5 or fewer items and didn't make a sheet, ask whether they'd like one before you finish.

End by reminding them that this conversation now holds what you read during the sweep, so once they've cleaned up they should delete the conversation, delete the checklist and empty their drive's trash.

Columns are Risk | Where (email, chat, drive or computer, with link where there is one) | What it is (no values) | Who can see it | Suggested action

- High. Live logins or keys, customer data seen by more people than need it, anything open to outsiders.
- Medium. Old customer exports, staff ID or HR files in shared spaces, customer bank details in chat.
- Low. Wifi passwords, stale info with no live risk.

Suggested action is one of Delete, Move to password manager then delete, Tighten sharing, or Flag to security contact (for things they can't remove themselves, like someone else's message or file). Use Move to password manager then delete for every login, key, token, recovery code or backup code they still need.

End with
- the logins they should treat as exposed and change (names only)
- a reminder to save anything they still need in the password manager before deleting it, and to put new passwords and keys straight into the password manager when they change them
- anything you couldn't check, plus the manual checklist
- a reminder that deleted files sit in the drive's trash for a while (30 days in Google Drive), so empty their own trash once they've cleaned up. Only a shared drive manager can clear shared drive files early, so tell them to send those to the security contact
- if you made the checklist sheet, a prompt to add anything else they find as they clean up, and a reminder to delete it and empty trash once every row is Done, because the sheet itself shows where everything sensitive sits
- one line they can send the security contact with counts only, e.g. "Sweep done. 6 found, 2 high, all cleaned up except 1 flagged to you"

## Roll up their status
If the company has a security workbook, offer to set their row in Step 3 of their team's tab. Use In progress now and Done once they say they've finished cleaning up, with the date. Ask before writing. Status and date only. Never counts, findings, file names or links, because the whole company can see the workbook. If they'd rather do it themselves, tell them where the row is.

If anything looks like phishing, fraud or a fake version of the company's website, tell them to report it to the security contact straight away.
