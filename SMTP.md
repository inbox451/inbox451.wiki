Inbox451 supports receiving e-mails from external sources acting as Mail Transfer Agent (MTA) and allows users to connect to it's SMTP server and send e-mails to the platform registered inboxes acting as Mail Submission Agent (MSA).


## Testing Mail Transfer Agent (MTA) 

### Requirements

- Generate an API Token
- Create a project and inbox (see setup)

### Setup

Let's use the API to create a Project and Inbox for testing the MTA feature.

### Creating the Project 

Let's create a project to hold the inbox were we wish to receive e-mails.

```shell
curl -X POST http://localhost:8080/api/projects \
  -H "x-api-key: REPLACE_WITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Project"}'
```

```json
{
  "id": 1,
  "created_at": "2025-06-15T17:39:07.434994Z",
  "updated_at": "2025-06-15T17:39:07.434994Z",
  "name": "Test Project"
}
```

Now that we have a project created let's create a "inbox" inside it, we will be using "inbox@example.com".

> Note: that this e-mail will need to match the allowed platform domains.


```shell
curl -X POST http://localhost:8080/api/projects/1/inboxes \
  -H "x-api-key: REPLACE_WITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"email": "inbox@example.com"}'
```

```shell
swaks --to inbox@example.com \
      --from sender@example.com \
      --server localhost:1025 \
      --header "Subject: Test Subject" \
      --body "This is a test email."
```

```shell
curl -X GET http://localhost:8080/api/projects/1/inboxes/1/messages \
  -H "x-api-key: REPLACE_WITH_API_KEY" \
  -H "Content-Type: application/json"
```

```json
{
  "data": [
    {
      "id": 1,
      "created_at": "2025-06-15T17:40:37.754332Z",
      "updated_at": "2025-06-15T17:40:37.754332Z",
      "inbox_id": 1,
      "sender": "sender@example.com",
      "receiver": "inbox@example.com",
      "subject": "Test Subject",
      "body": "This is a test email.\r\n\r\n\r\n",
      "is_read": false
    }
  ],
  "pagination": {
    "total": 1,
    "limit": 10,
    "offset": 0
  }
}
```