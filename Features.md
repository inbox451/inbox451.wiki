## E-mail testing platform

This is the feature list for version 1.0 of mercury

- Single organization
- Single smtp domain (to eg: mailtest.example.org)
- Ability to login with OpenID Connect (OAuth)
- Multiple inboxes: 
- Multiple forwarding rules: matching sender, recipients (to, cc, bcc), subject) to given inbox
- REST API Support
- Message visualization using IMAP and Web View
- Team concept ties users to inboxes


## Questions

- Are e-mail alias the something as forward_rules? 

## Out of scope

This features are deemed out of scope, meaning that for version 1.0 we are not considering them.

- Supporting multiple organizations
- Supporting multiple smtp subdomains under a organisation 
- Supporting SMS
- Complex role and permission model: based on resource and actions
- Email alias
