# Parts 2 to 4. Systems, partners and offboarding

A lot of breaches now come through a partner's software or account. A vendor being SOC 2 compliant is a good sign, but it doesn't stop it being breached, so always check what access it has and what data it keeps as well.

Write results into the workbook's Systems, Offboarded systems and New partners tabs, after asking. If there's no workbook yet, offer Part 1 first, or give the results as a table in the reply.

## Part 2. Review current systems and partners

### Ask first
Ask whether they want you to trawl for every system the business uses, or only review a list they give you. Trawling reads their email and store admin, so get a yes before you start.

### Find the systems
Use whichever of these you can reach. Note where each system came from.
- The workbook's Systems and Access tabs, or any access register they point you to.
- Email. Search the last 12 months for invoices, receipts, renewals, trial and welcome emails, e.g. invoice, receipt, subscription, renewal, "your plan", "welcome to", "verify your email", "new sign-in". Group by sending company. Leave out personal purchases and suppliers of physical goods.
- The store admin. On Shopify, the store's apps are under Settings, then Apps and sales channels, and each app's page shows what store data it can access. Read it with a browser tool if you have one. Otherwise ask them to paste or screenshot the list. Don't rely on the store connector for this, since it may not list other apps' access.
- Google Workspace. Third-party apps connected to company accounts are in the Admin console under Security, then Access and data control, then API controls. Only admins can see it, so ask the admin for the list if you can't reach it.
- Slack. The workspace's apps are on the workspace's Manage apps page. Ask an admin for the list if you can't reach it.
- Agencies, freelancers and contractors with logins. Ask, and check the Access tab.

Show the combined list and ask them to add anything missing and remove anything wrong before you research it.

### Check each system
For each one, read the vendor's own public pages (trust centre, security page, privacy policy, data processing agreement, help docs) and search "[vendor] data breach". Record, with a source link
- Security certification. SOC 2 Type II, ISO 27001, other, or None found. Unless the vendor has shared the report itself, note that it's the vendor's own claim.
- Data retention. How long they keep the company's data and its customers' data, during and after the contract.
- Deletion. Whether they delete on request and confirm it.
- Public breaches in the last two years.
- Data it holds. Customer, Payment, Staff, Business or None.
- Access it has compared with what it needs. For store apps, compare the data each app can access with what it does for the business. A reviews app reading orders makes sense. A badge app that can edit customers and orders doesn't. Flag write access to customers, orders, payments or discounts, and any customer data access the app doesn't need.
- Risk, using the workbook's risk key. Go up a level if the vendor has had a public breach in the last two years, publishes no security information, or has more access to customer data than it needs.

If something isn't published, write "Not found". Don't guess, and don't count a marketing claim like "bank-grade security" as a certification.

Only use pages on the vendor's own domain. Search results often include similarly named companies, staging sites and reseller pages. A hosting provider's certification (e.g. AWS, Google Cloud or Heroku being ISO 27001 certified) is not the vendor's own, so don't record it as the vendor's certification.

### Next steps
Set Next step for each system.
- Keep. Nothing to do.
- Cut access. It has more access than it needs.
- Ask vendor. Certification, retention or deletion is Not found.
- Replace. High risk with no fix, e.g. a recent breach and customer data access.
- Remove. Nobody uses it any more. Add it to the Offboarded systems tab once it's removed or cancelled.

Then list which systems need an email, grouped by template, and ask which ones to draft (see email-templates.md). Tell them each system's owner is responsible for its next step, and that the rows also show on their team tab's Step 2.

## Part 3. Check offboarded systems
- Ask which systems, apps, agencies and contractors they've stopped using in the last few years. Add any marked Remove in the Systems tab. With a yes, also search email for cancellations, e.g. "cancelled", "subscription ended", "account closed", "sorry to see you go".
- For each one, search email for written confirmation from the vendor that the company's data was deleted. If you find it, set Deletion confirmed to Yes and link the email. If not, set it to No.
- Check the Access tab to make sure nobody still has a login, and ask whether the account itself is closed.
- Offer to draft a deletion request for every No.

## Part 4. Assess a new partner before onboarding
Run this before anyone signs up, adds an app, or gives an agency or contractor access.
- Ask what it's for, who wants it, what data and access it would get, and who'll own it.
- Research it the same way as Part 2.
- Rate the risk with the risk key. High risk partners need the security contact's OK before anyone signs up.
- Offer to draft the pre-onboarding questions email.
- Add it to the New partners tab with its status.
- Finish with a one-line recommendation. Go, go with conditions (list them, e.g. narrower access, 2FA on, named logins for each person, a signed data processing agreement), or don't go.
- Once it's approved and set up, add it to the Systems tab and the Access tab with an owner.
