# Microsoft 365. What changes from the other guides

Read this alongside the part you're doing whenever the business uses Outlook, OneDrive, SharePoint, Teams or Excel. Everything in the other guides still applies. This only covers what's different. If they use both Google and Microsoft, do the work in each, because old files and logins get left behind in the one people use less.

Microsoft moves its menus around. If a page isn't where this says, search Microsoft's own support site for it by name.

## What Claude can reach
- The Microsoft 365 connector reads Outlook, OneDrive, SharePoint and Teams. For a work account, a Microsoft Global Administrator has to approve it for the business once. On Claude's Team and Enterprise plans, an Owner adds it in Claude first. If it isn't connected, suggest it, say who has to approve it, and carry on with the manual steps below.
- For a work account, saving files and email drafts only works if the business's admins allow write actions. Check which tools you have before you offer to save anything.
- A personal Microsoft account, such as Hotmail, connects Outlook and OneDrive only, with no admin needed. It doesn't work on Claude's Team and Enterprise plans, so use the manual steps there.
- It may not show who a file is shared with. Never assume a file is private. Write "Sharing not checked" and give them the manual check below.
- It doesn't create Teams channels or change sharing. The person does those.

## Words that change
| The guides say | On Microsoft |
|---|---|
| Google Sheet | Excel workbook in OneDrive or SharePoint |
| Drive, My Drive | OneDrive |
| Shared drive | SharePoint site, or the Files tab of a Teams channel |
| Anyone with the link | Anyone |
| Company domain only | People in [company] |
| Named people only | People you choose, or Specific people |
| Admin console | Microsoft 365 admin center, and the Entra admin center for sign-in settings |
| 2FA, 2-Step Verification | Multifactor authentication (MFA) |
| Trash | Recycle bin. In a work account, files can stay for up to 93 days, and SharePoint has a second one that only site admins can empty |

## Quick start
**Require 2FA for everyone.** The admin turns on security defaults, which is free. It's in the Entra admin center, on the Properties page. Everyone then has to set up MFA. Admins are asked at every sign-in and everyone else when Microsoft thinks it's needed. If the business already uses Conditional Access policies, leave security defaults alone and have whoever set them up check that every user is covered.

Before they turn it on
- Tell the team what's coming and when, so nobody gets locked out.
- Keep a second admin account with its own MFA method.
- Check for old printers, scanners or apps that send email with only a password, because those can stop working.

**See who has access.** Ask the admin for these. A screenshot is fine.
- Staff. Microsoft 365 admin center, Users, Active users.
- Outsiders. Microsoft 365 admin center, Users, Guest users.
- Admins. Microsoft 365 admin center, Roles. Aim for at least two and no more than a few.
- Connected apps. Entra admin center, Enterprise applications.

When someone leaves, block their sign-in first and delete the account later.

**Set the sharing rule.** In the SharePoint admin center, under Policies, then Sharing, the admin can stop people creating Anyone links across OneDrive and SharePoint. Check what depends on open links first, such as product feeds or forms, because links already in use can stop working.

## Part 1. Workbook and register
- Make both as Excel files, fully built, then save them in one step if you can write to their OneDrive or SharePoint. If you can't, give them the finished files to upload.
- The formulas are the same. Use a Yes or No dropdown where the workbook guide says checkbox, so they work in every version of Excel.
- Open each one in Excel for the web, so several people can edit at once.
- Sharing the workbook. Share, then link settings, then People in [company], with Can edit on.
- Sharing the register. Share, then link settings, then People you choose, and add the names. Don't keep it in a Teams channel or a SharePoint site the whole company can open, because everyone in it would see the file.
- Security channel. In Teams, on the main company team, add a standard channel called Security. The person creates it. Give them the pinned post from the workbook guide.

## Part 2. Finding systems
- Search Outlook the same way as Gmail.
- Entra admin center, Enterprise applications, lists the apps people have connected to company accounts. Only admins can see all of it, so ask for a screenshot.
- Teams apps are in the Teams admin center, under Manage apps.
- Ask about Power Automate flows. They can hold keys and copy customer data between systems.

## Part 5. Sweep
Use the same search words and the same limits.
- Email. Outlook inbox, sent mail and archive.
- Files. OneDrive, plus SharePoint and Teams files they own or created. Desktop and Documents often sync to OneDrive on Windows, so expect exports and ID scans there.
- Chat. Teams chats, group chats and channels, including their chat with themselves.
- Save the private checklist as an Excel file in their own OneDrive, never SharePoint or Teams. If you can't save there, give it to them as a file.

Add these to the manual checklist
- Notes. Search OneNote and Sticky Notes for password, login and key. People keep logins there and you may not be able to see them.
- Files shared with others. In OneDrive on the web, open Shared, then the view of what they've shared. For anything sensitive, choose Manage access and remove Anyone links.
- Forwarding and rules. Outlook on the web, Settings, Mail, then Rules, then Forwarding.
- Sign-ins and devices. Their Microsoft My Account page, then My sign-ins (or Recent activity) and Devices.
- Connected apps. Their Microsoft My Apps page. Flag anything they don't recognise.
- Passwords saved in Edge.
- Recycle bin in OneDrive, and Deleted Items in Outlook, once they've cleaned up.

## Part 7. If a Microsoft account is taken over
The admin does these, after a screenshot of anything suspicious. If there's no other admin, contact Microsoft support by phone.
1. In the Microsoft 365 admin center, open the user and block sign-in.
2. Reset the password from a clean device, and sign the user out of all sessions. A new password alone doesn't remove someone who's already signed in.
3. Check the MFA methods and devices on the account, and remove any nobody recognises. Attackers add their own.
4. Check mailbox forwarding and inbox rules. Some rules can be hidden from Outlook, so an admin or IT provider needs to check with Microsoft's admin tools.
5. In the Entra admin center, check Enterprise applications for an app that was approved around that time, and check no new admins were added.
6. Look through sent items, deleted items and sign-in logs.
7. Unblock the user once all of that is clean.

Lost Windows device. Use the company's device manager, such as Intune, if there is one. Otherwise block sign-in and sign the user out of everything.
