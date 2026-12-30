# Quick start. A plan that fits, then the first fixes

For an owner or security lead who hasn't done any of this. It works out what matters most for this business, then covers the accounts that would hurt most to lose. The person makes every change themselves. It takes about 35 minutes at any size, or longer if they need to set up a password manager, so say so.

Nothing needs connecting for this. Give them a whole section at a time, then one check-in card for the section, not one after every account. If they use Microsoft 365, read the microsoft guide too and give them Microsoft's steps.

## 1. Seven quick questions, one at a time (2 minutes)
Follow "How to ask questions" in the main instructions. Send one card, wait, then send the next. Leave out any they've already answered. If the first answer is that they've been hacked, stop asking and go to Part 7.

| Label | Question | Options | Pick |
|---|---|---|---|
| Right now | Has something already gone wrong? | No, we want to get ahead of it / Yes, we think we've been hacked / Something nearly went wrong / Not sure | One |
| Team size | How many people work in the business? | 1 to 5 / 6 to 20 / 21 to 50 / More than 50 | One |
| Email, files | What do you use for email and files? | Google (Gmail, Drive) / Microsoft 365 (Outlook, OneDrive) / Both / Not sure | One |
| Outsiders | Who outside the business has a login to your systems? | Agencies or freelancers / A warehouse or 3PL / Nobody / Not sure | Any |
| Lately | Do any of these apply to you right now? | People have left in the last few months / We've added apps or switched systems / A big sale or peak season is within six weeks / None, or not sure | Any |
| In place | Which of these do you definitely have? Leave out any you're not sure about. | A password manager / 2FA required for everyone / Cyber insurance / None, or not sure | Any |
| Main worry | What worries you most? | Customer data getting out / Fake copies of our store / Paying a fake invoice / Being hacked in general, or not sure | One |

If they've added apps or switched systems, ask which, straight after that card, with We've added apps / We've switched store, email or warehouse system / Both as options. It isn't one of the seven, so tell them it's a quick follow-up. Switching means checking the old system deleted their data.

If something nearly went wrong, ask what happened next, on its own, as a typed answer. It then replaces the main worry question.

If they're not sure whether something has gone wrong, ask what made them wonder, with A strange login or password reset / A payment or invoice that looked wrong / An odd message or link / Nothing specific as options. Go to Part 7 for any of the first three. For nothing specific, carry on, and start section 3 with the check of signed in devices. This also replaces the main worry question.

For everything else, not sure means it isn't set up. Follow "When they're not sure" in the main instructions.

Don't ask which teams they have, what chat they use or what the store runs on here. The workbook asks about the first two when it needs them, and section 3 covers the store.

If they say "not sure" or "try to find out" about who has a login, plan as if someone outside does, and give them the plan first with that as one of the risks. Then help them check in section 4. Don't start searching before they have a plan.

## 2. The plan (3 minutes)
Keep it to one screen.
- Their top three risks, in order, each with one line on why it matters for them. Use their own answers, not general advice.
- What to do about each one, who does it and roughly how long it takes.
- Anything you've assumed isn't set up because they weren't sure. Give each one a quick first check, e.g. "Ask whoever pays the insurance whether the policy covers cyber."
- What they can skip or leave for later, and why. Never put something they weren't sure about under skip because they might already have it.
- Who to call if something goes wrong. The questions don't ask, so plan as if nobody has been named, and add naming a security contact and a backup.
- One finish date for everyone, about a week away. In a bigger business each team lead runs their own team's part, so nobody waits for anyone else.

Send the plan as a message, then one card, "Does this plan look right?" with Yes, start on number 1 / Change something / Not now as options. Start as soon as they say yes. Don't wait for a perfect plan.

What the answers usually point to
| If they say | Put this first |
|---|---|
| No 2FA, shared logins or no password manager, or not sure | Lock the main accounts, section 3, then require 2FA for everyone |
| Worried about hacking in general, or not sure what worries them most | Lock the main accounts, section 3. Stolen logins are one of the most common ways in |
| Not sure who has a login | Check the user lists, section 4 |
| No cyber insurance, or not sure | Section 5. It doesn't come ahead of locking the accounts |
| People have left, or agencies and freelancers have logins | Remove old access, section 4, then Part 2 starting with outside access |
| They've added apps or switched systems | Part 2, high risk apps first. If they switched store, email or warehouse system, Part 3 for the old one too |
| Worried about customer data getting out | Part 5, starting with the teams that handle customer lists and exports |
| Worried about fake copies of the store or its ads | Part 6 |
| Worried about paying a fake invoice | The call back rule in section 5, starting with whoever pays the bills |
| Something nearly went wrong | Whatever it was, before anything else |
| A big sale or peak season is within six weeks | Only the top three. Leave the reviews until it's over |

How the size changes it
- 1 to 5 people. The main accounts, then each person's sweep, then one simple checklist sheet. No team tabs.
- 6 to 50 people. The main accounts, then the workbook so every team can start, then sweeps and partner reviews at the same time.
- More than that. The same, but only ask for the departments and their leads. The leads add their own people.

## 3. Lock the accounts that matter most (15 minutes)
Do these in order, leaving out any that are already done. In a bigger business, hand each one to whoever runs that account, so they all happen at the same time. Whoever controls the email account can usually reset everything else. If you can't already tell what the store runs on, ask first, with Shopify / WooCommerce / BigCommerce / Adobe Commerce (Magento) as options.
1. Company email, starting with the admin account
2. Password manager
3. Store admin, starting with the store owner's account
4. Bank and payment accounts
5. Domain registrar, where the website address is registered

For each one
- Use a password that isn't used anywhere else, saved in the password manager. The password manager's own master password and recovery kit stay somewhere safe offline.
- Turn on 2FA. A passkey or security key is strongest, then an authenticator app. Text message codes are better than nothing. Save the backup codes before moving on. Keep the ones for email and the password manager offline with the recovery kit, so losing one phone doesn't lock them out of everything. Add a second device or security key, and a second admin where the system allows it.
- Check the recovery email and phone number are theirs.
- Look at the devices signed in. If there's one they don't recognise, screenshot it, sign it out, then stop and go to Part 7.

### Then require 2FA for everyone
Turning it on for each account only works if everybody does it. If there's more than one person, have the admin make it a rule. Tell the team the date first, and give them about a week to set it up, so nobody gets locked out.
- Google. Admin console, Security, Authentication, 2-Step Verification. Turn on enforcement from a date, and set a short enrolment period for new starters.
- Microsoft 365. Security defaults, as described in the microsoft guide.
- Slack. The workspace's authentication settings let an owner require 2FA for everyone.
- Store, email marketing and helpdesk. Use the setting that requires it if there is one. If there isn't, check each person on the user list.

## 4. Remove old access (10 minutes)
Claude often can't see these lists, because most systems only show them to admins. Don't spend time trying. Tell them where each list is and ask them to look, or to send a screenshot with anything private covered. Go through it with them and point out anyone who looks external, has more access than they need, or shares a login.
- Store. If you still don't know what the store runs on, ask with the card from section 3 first. On Shopify, Settings, then Users, for staff and collaborators. On other platforms, the admin's user or staff list.
- Google. Admin console, Directory, Users.
- Microsoft 365. The staff, guest and admin lists in the microsoft guide.
- Ads and social. Business settings, People and Partners in Meta. Access and security in Google Ads.
- Email marketing, helpdesk, warehouse and 3PL. Each one's user list, in its settings.

If they'd like you to search their email for invites and access alerts as well, get a yes first and say it only finds some of them.

- If agencies, freelancers or a warehouse have logins, start with those.
- In the store admin and company email, look at the list of users. Find anyone who has left, and any agency or contractor who has finished. Suspend them or take away their access rather than deleting the account, because deleting it can delete their files or break an app they set up. Delete it later, once anything the business needs has been moved.
- Look at the list of apps on the store. Note any nobody recognises or uses, and check with the team before removing them, in case something depends on one.

## 5. Agree what happens if something goes wrong (5 minutes)
- Name one security contact and a backup.
- Tell everyone to call them, not email, if something looks wrong. No blame for clicking a bad link. Speed matters more.
- Agree that nobody changes bank details or sends an urgent payment because of an email or message. They call back on a number they already have.
- Find out if the business has cyber insurance. If it does, the insurer's plan leads if something goes wrong, so save the incident phone number and policy number.
- If nobody's sure, check the business insurance policy or ask the broker first, because cyber cover can be part of a wider policy. Until someone confirms it, plan as if there isn't any.
- If there isn't any, suggest they ask their business insurance broker for a quote. Ask what it covers for lost sales, stolen payments, breach costs and a supplier's outage, and what security they need in place first, because many insurers ask for 2FA. The decision is theirs. Don't recommend an insurer or say a policy is right for them.
- Keep the security contact's, the bank's and the insurer's numbers somewhere that isn't email or chat.

## What's next
Finish with a short list of what's done and what's left, without any passwords or codes. Then use a card to offer the next item in their plan. If there's no plan, offer the sweep (Part 5) for a team of up to 5, or the workbook (Part 1) for a bigger one.

## Keep it going
Security slips when nobody looks at it. Suggest the lead sets their own calendar reminder for 15 minutes a month.
- Has anyone joined, left or changed role? Update their access.
- Any new apps, agencies or contractors? Assess them (Part 4).
- Any new fakes? Run the search again (Part 6).
- Which statuses are still open? Chase those only.

Run the sweep again every six months, and before a big sale or peak season.
