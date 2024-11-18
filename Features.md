## E-mail testing platform

This is the feature list for version 1.0 of mercury:

- Single organization 
- Ability to login with OpenID Connect (OAuth)
- Single smtp domain (to eg: mailtest.example.org)
- Multiple inboxes
- Multiple forwarding rules: matching sender, recipients (to, cc, bcc), subject) to given inbox
- REST API Support
- Message visualization using IMAP and Web View
- Project concept ties users to inboxes


## Questions

- How do we manage assigning users to inboxes? When a user creates an inbox how does he tie it to a give project, can an inbox be created without being assigned to a team? 
- Are e-mail alias the something as forward_rules? 

## ERD Diagram

### User -> Project -> Inbox concept

Here is the proposed solution for the current proposal, the important are the models and not their individual fields at the moment.

```mermaid
erDiagram
    User ||--o{ ProjectMember : "belongs to"
    Project ||--|{ ProjectMember : "has"
    Project ||--|{ Inbox : "owns"
    Inbox ||--|{ ForwardRule : "has"
    Inbox ||--|{ Message : "contains"
    
    User {
        uuid id
        string external_id
        string email
        string name
        timestamp created_at
    }
    
    Project {
        uuid id
        string name
        string description
        timestamp created_at
    }
    
    ProjectMember {
        uuid id
        uuid user_id
        uuid team_id
        enum role
        timestamp created_at
    }
    
    Inbox {
        uuid id
        uuid team_id
        string name
        string email_address
        boolean is_active
        timestamp created_at
    }
    
    ForwardRule {
        uuid id
        uuid inbox_id
        string pattern_type
        string pattern_value
        int priority
        boolean is_active
    }
    
    Message {
        uuid id
        uuid inbox_id
        string message_id
        string from_address
        string subject
        jsonb recipients
        timestamp received_at
    }
```

## Out of scope

This features are deemed out of scope, meaning that for version 1.0 we are not considering them.

- Supporting multiple organizations
- Supporting multiple smtp subdomains under a organisation 
- Supporting SMS
- Complex role and permission model: based on resource and actions
- Email alias
