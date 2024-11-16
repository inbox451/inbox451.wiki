## Rule Evaluation Functionality

The rule engine is designed to process incoming emails and route them to the appropriate inboxes based on user-defined forwarding rules. Key aspects include:

- **Inbox-Centric Rules**: Each inbox can have multiple forwarding rules associated with it. These rules determine how emails are handled upon receipt.
- **Pattern Matching**: Rules utilize simple pattern matching (e.g., "ends with", "contains") on email attributes like recipient addresses to decide if an email should be forwarded.
- **Priority System**: Rules have a priority level that dictates the order in which they are evaluated. Lower numbers represent higher priority.

## Email Flow Diagram

```mermaid
sequenceDiagram
    participant Sender as Email Sender
    participant Service as Email Service
    participant RuleEngine as Rule Engine
    participant Inbox as Target Inbox
    Sender--)Service: Send Email
    Service--)RuleEngine: Process Email
    RuleEngine--)RuleEngine: Evaluate Forwarding Rules
    alt Rule Matches
        RuleEngine--)Inbox: Forward Email
        Inbox--)Inbox: Store Email
    else No Match
        RuleEngine--)Service: Discard or Default Action
    end
```

## How the Rule Evaluation Works

1. **Email Reception**: An email is received by the Email Service.

2. **Rule Retrieval**:
   - The Rule Engine fetches all active forwarding rules associated with the inboxes owned by the team.
   - Rules are specific to each inbox, allowing fine-grained control over email handling.

3. **Rule Evaluation**:
   - Rules are sorted based on their priority (lower numbers have higher priority).
   - For each rule, the engine checks if the email matches the defined pattern:
     - **Pattern Types**: "ends with", "contains", etc.
     - **Pattern Values**: Specific strings or domains to match against the email's recipient address.

4. **Action Execution**:
   - **If a Rule Matches**:
     - The email is forwarded to the specified inbox associated with the matching rule.
     - The email is stored in the inbox's message store.
     - Further rule evaluation can be stopped if only the highest priority match is needed.
   - **If No Rule Matches**:
     - A default action is taken (e.g., the email is discarded or sent to a default inbox).

5. **Message Storage**:
   - All processed emails are stored as messages within their respective inboxes for retrieval and further actions.

## Structure

**ForwardRule:**

```go
 type ForwardRule struct {
    ID          string    `json:"id"`
    InboxID     string    `json:"inbox_id"`
    PatternType string    `json:"pattern_type"` // e.g., "endsWith", "contains"
    PatternValue string   `json:"pattern_value"`
    Priority    int       `json:"priority"`    // Lower number = higher priority
    IsActive    bool      `json:"is_active"`
}
```

Matching Function example:

```go
func matchRule(email Email, rule ForwardRule) bool {
    switch rule.PatternType {
    case "endsWith":
        return strings.HasSuffix(email.Recipient, rule.PatternValue)
    case "contains":
        return strings.Contains(email.Recipient, rule.PatternValue)
    default:
        return false
    }
}
```