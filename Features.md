## E-mail testing platform

This is the feature list for version 1.0 of mercury:

- Single organization 
- Ability to login with OpenID Connect (OAuth)
- Single smtp domain (to eg: mailtest.example.org)
- Multiple inboxes
- Multiple forwarding rules: matching sender, recipients (to, cc, bcc), subject) to given inbox
- REST API Support
- Message visualization using IMAP and Web View
- Team concept ties users to inboxes


## Questions

- How do we manage assigning users to inboxes? When a user creates an inbox how does he tie it to a give team, can an inbox be created without being assigned to a team? 
- Are e-mail alias the something as forward_rules? 

## Out of scope

This features are deemed out of scope, meaning that for version 1.0 we are not considering them.

- Supporting multiple organizations
- Supporting multiple smtp subdomains under a organisation 
- Supporting SMS
- Complex role and permission model: based on resource and actions
- Email alias
