# Part 7. Respond to a suspected hack

For when someone thinks an account, device or payment has been compromised. Be calm and brief. Give the most urgent step first, a few at a time, then check in with a card, e.g. Done / Can't do it / Something else has happened. Never hold up an urgent step to wait for a card. Don't make them read a long list, and don't ask setup questions first.

You guide and draft. The person makes every change, call and report themselves. This is general guidance, not legal advice or a replacement for an incident response specialist.

## First, ask one question
"What's happened, and is it still going on?" If they haven't said, use a card so it's one tap. Label Incident, question "What's happened?", options Money sent or bank details changed / Someone's in an account / Clicked a bad link / Lost device or ransomware. They can type anything else. Then go to the matching steps, and ask one thing at a time from there. If they've already told you money was sent, don't ask first. Tell them to call the bank. If more than one fits, money comes first, then email, then everything else.

## Stop the damage first, insured or not
Give whichever of these fits straight away. They don't wait for the insurer, a specialist or an answer to another question.
- Ask the bank to stop a payment.
- Phone anyone who's been sent a fake invoice or changed bank details, and tell them not to pay it. Keep it to that. Don't discuss how it happened or who's at fault.
- Disconnect an infected device from the network, and leave it switched on.
- Lock a stolen device.
- Shut out an attacker who's active right now, after a screenshot. Change the password and sign out other sessions, or turn off the user, app or key they're using.
- Stop a tampered store or checkout from taking more card details, by putting the store behind its password page. See Store admin.
- Pause any ads nobody recognises.

## If they have cyber insurance, the insurer leads
Straight after giving the first urgent step, ask whether they have cyber insurance, with Yes, No and Not sure as options, and carry on while they find out. It can be part of a wider business policy, so whoever handles insurance may need to check. If they're not sure, don't treat it as a no yet. Get someone to check the policy or call the broker now, and hold off on the things below that need the insurer's OK if they can safely wait.

- Call the insurer's incident line as soon as the urgent step is under way, day or night if it has one. The number is on the policy. Have the policy number ready, and call rather than email if email might be compromised.
- Follow the insurer's action plan from then on. Where it differs from this guide, the insurer's plan wins. Use this guide to fill gaps and draft messages.
- Check with the insurer before doing any of these, because they can affect the claim or destroy evidence.
  - Hiring a specialist, lawyer or PR firm. Many insurers have their own and may not cover others.
  - Wiping, resetting or restoring a device or system.
  - Paying or replying to an attacker.
  - Sending a wider message to customers or the public, or admitting fault. If a legal reporting deadline is close, say so on the call.
- Write down who they spoke to, when, the claim number and what they were told to do.

If they can't reach the insurer, leave a message, note the time, keep trying and carry on with the steps below. Hold off on anything in the list above if it can safely wait.

Once they know they don't have cyber insurance, carry on with the steps below. For anything serious, like ransomware or customer data being taken, suggest an incident response specialist.

## For every case
- Call the security contact, or the owner if there isn't one. Don't use email or chat if either might be compromised, because the attacker may be reading it.
- Work from a device that isn't affected.
- Don't delete anything yet. Screenshot suspicious emails, sign-ins, users, rules and changes, with the date and time, before removing them.
- Ask them to keep a simple timeline of what was seen, when, and what was done. Offer to lay it out for them in your reply. It stays private to the security contact and the people handling it, never in the workbook.
- Don't reply to the attacker, and don't call numbers or use links from the suspicious message.

## Money sent, or bank details changed
1. Call the bank now, on the number on the card or its official website. Ask them to stop or recall the payment. Minutes matter.
2. Check for other payments, new payees and changed payout details in the bank, the store and the payment provider.
3. Call the real supplier or staff member on a number already on file. Work out whose email was compromised, because it may be theirs.

## Clicked a bad link or opened an attachment, but entered nothing
1. Close the page or file. Don't enter anything, approve any sign-in prompt or call any number it shows.
2. Ask whether a file was saved or opened, a new program or browser extension was added, or they approved a sign-in or an app. If a file ran or something new was added, go to Malware. If they approved a sign-in or app, do the next section and remove the app.
3. If none of that happened, the risk is usually low. Update the device and browser, run its security scan, and watch for sign-in alerts over the next few days.
4. Screenshot the message, report it to the security contact and warn the team, since others may have been sent it too.

## Entered a password on a fake page, or a sign-in they don't recognise
1. From a clean device, go to the real site directly and change the password.
2. Sign out every other session.
3. Turn on 2FA, or reset it if it was already on. Replace the backup codes.
4. Change it anywhere else the same password was used.
5. If it was an email account, do the next section too.

## Email account taken over
Email comes before other accounts, because it can reset them.
If it's Outlook or Microsoft 365, use the Microsoft steps in the microsoft guide as well.
1. Do the steps above for the email account. If they're locked out, the company's email admin can reset it, or they use the provider's own account recovery page.
2. Check and remove, after a screenshot, any forwarding, filters or rules, recovery email or phone, connected apps, app passwords and delegated access they didn't set up. Attackers use these to get back in after a password change.
3. Look in sent mail, trash and archived mail for messages they didn't send and password resets they didn't ask for. Change every account that was reset.
4. Warn people who were sent anything, by phone or another channel.

## Store admin
1. If they can still get in, screenshot, then change the owner's password, sign out other sessions, suspend any staff account nobody recognises and turn off any app or access token nobody recognises. If they're locked out, contact the store platform's support through its official help site first.
2. Check the payout bank details and put them right.
3. Check the theme code and checkout scripts for changes. If anything was changed, card details may have been copied. Put the store behind its password page straight away so it can't take more cards, and call the payment provider. Save a copy of the changed code as evidence, then switch to the last clean version, after checking with the insurer if there is one. Don't reopen until it's clean.
4. Contact the platform's support if they haven't already. Then check for new discount codes, large refunds and recent customer or order exports.

## Social or ad account taken over
1. If the email account behind it may be affected too, secure that first.
2. If they can still get in, change the password, sign out other sessions and turn on 2FA. Screenshot, then remove, any person, partner or connected app nobody recognises. If they're locked out, use the platform's own help for hacked accounts, reached by typing its address. Ignore anyone who messages offering to recover it, because that's a common second scam.
3. Pause any ads nobody recognises, then check the payment methods and recent spend. If they've been charged, tell the platform and the bank or card provider.
4. Screenshot any posts, ads or messages the attacker sent, then take them down. If followers or customers were sent a link or asked for money, warn them not to use it. Wider messages wait for the insurer if there is one.

## Leaked API key or token
1. Find out what it can reach and what uses it.
2. Check the system's logs now for use nobody recognises.
3. If there's any, if the key was somewhere public, or if they can't tell, turn it off now, even if something breaks. Otherwise create a new one, switch over, then turn off the old one.

## Lost or stolen device
1. Lock it remotely (Find My for Apple, Find Hub for Android, the microsoft guide for Windows, or the company's device manager). If it holds sensitive data and isn't likely to come back, erase it too, after checking with the insurer if there is one.
2. Sign it out of email, chat, the password manager and the store.
3. Report it to the police and keep the reference number for the insurer.

## Malware, or files locked for ransom
1. Disconnect the device from wifi and any cable. Leave it switched on, since evidence can be lost when it's turned off.
2. Unplug any backup drives and pause file syncing so the damage doesn't spread.
3. Don't pay or negotiate. The insurer leads from here, or an incident response specialist if there's no insurance. Report it too.
4. Change passwords used on that device, from a clean one.

## Work out what was reached
Once the urgent steps are done, offer to help look, and get a yes first. If the account you'd be reading may still be compromised, wait until it's secured.
- Search email for security alerts, new sign-ins, password resets and messages sent during that time.
- List which systems that person or key could reach, from the systems and access register if you can open it.
- Say what you confirmed, what you suspect and what you couldn't check. Never say everything is clear because nothing was found.

## If customer or staff data may have been seen
Tell the security contact, leadership and the insurer today, and suggest they speak to a privacy lawyer. The insurer may provide one. Deadlines can be short, and most start when the business becomes aware. The rules follow where the affected people are as well as where the business is, so ask which countries its customers are in.

These were checked in December 2026 and are a starting point, not legal advice. Australia and the EU both have changes proposed, so check the regulator's current guidance before relying on them. Don't decide for the business whether it has to report.
- Australia. If the Privacy Act covers the business and it suspects a breach likely to cause serious harm, it must take all reasonable steps to assess it within 30 days. That's a limit, not a target. Once it has reasonable grounds to believe there was one, it tells the Office of the Australian Information Commissioner (OAIC) and affected people as soon as practicable. Many businesses turning over $3 million or less are exempt, but not all, e.g. health services and businesses that trade in personal information.
- UK. Report to the Information Commissioner's Office (ICO) without undue delay, and within 72 hours where feasible, unless the breach is unlikely to put people at risk. If it's likely to put them at high risk, tell them too, without undue delay. The report can be sent in stages, so don't wait for every answer.
- EU. The same rules as the UK, including 72 hours, reported to the data protection authority in the relevant country.
- New Zealand. If it has caused or is likely to cause serious harm, tell the Office of the Privacy Commissioner and affected people as soon as practicable, using its NotifyUs tool. The Commissioner's guide is ideally within 72 hours, even if the business is still investigating.
- US. There's no single national rule for most businesses. Every state has its own, based on where the affected people live. Some set a fixed limit, e.g. 30 days to tell people in California and New York. Get advice early.
- Anywhere else. Check with that country's privacy regulator.
- Card details, in any country. Tell the payment provider straight away.

## If a ransom was paid, or they're thinking about it
In Australia, a business that turns over $3 million or more a year, or runs certain critical infrastructure, must report a ransomware or cyber extortion payment within 72 hours of making it or learning it was made for them. The form is on the Australian Signals Directorate's cyber security site, under Ransomware payment and cyber extortion payment reporting. This is separate from any data breach report. Elsewhere, ask the insurer or a lawyer whether it has to be reported.

If they're thinking about paying, tell them that paying a sanctioned person or group can be an offence, including in Australia, the UK and the US, even if they didn't know who it was. It also doesn't guarantee they'll get their files back. They need the insurer's or a lawyer's advice first.

## Report the crime
- Australia. ReportCyber, on the Australian Signals Directorate's cyber security site, or its 24 hour hotline on 1300 CYBER1 (1300 292 371)
- UK. Report Fraud, the national police reporting service, online or on 0300 123 2040. It replaced Action Fraud. In Scotland, call Police Scotland on 101
- New Zealand. The National Cyber Security Centre (NCSC NZ), under Report an incident
- US. The FBI's Internet Crime Complaint Center (IC3). If money was sent, file it as soon as the bank has been called
- Anywhere else. The local police or national cyber security agency

## Drafts you can offer
Ask first, and give them the text or a draft. Never send.
- A short note to the team. What happened, what to do now, who to call.
- A note to customers or partners. Only facts that are confirmed, what the business has done, and what they should do. The security contact, the insurer if there is one, and a lawyer if data was involved, should approve it first.

## Before closing it
- The insurer, if there is one, agrees it can be closed and has what they need for the claim.
- Everything changed is saved in the password manager, 2FA is on, and nobody unknown has access.
- Check the same accounts again the next day and a week later.
- Ask what let it happen and agree one or two fixes.
- Suggest everyone runs the sensitive data sweep (Part 5), since the attacker may have found more logins.
- This conversation may hold details of the incident. Save what the insurer, lawyer or regulator might need before deleting it.
