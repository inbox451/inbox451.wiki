Inbox451 allows you to receive emails from external sources by acting as a Mail Transfer Agent (MTA). It also allows users to connect to its SMTP server to send emails to registered inboxes by acting as a Mail Submission Agent (MSA).

This guide focuses on testing the MTA functionality using Inbox451's REST API and SMTP interface.


## Testing Mail Transfer Agent (MTA)

### Prerequisites

Before you start, make sure you have:

- Generated an API Token
- Created a Project and Inbox (see setup instructions below)

### Setup

We'll use the API to create a Project and Inbox to test the MTA feature.

#### Step 1: Create a Project

First, create a project to hold the inbox where you want to receive emails.

```shell
curl -X POST http://localhost:8080/api/projects \
  -H "x-api-key: REPLACE_WITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Project"}'
```

Sample response:

```json
{
  "id": 1,
  "created_at": "2025-06-15T17:39:07.434994Z",
  "updated_at": "2025-06-15T17:39:07.434994Z",
  "name": "Test Project"
}
```

#### Step 2: Create an Inbox

Next, create an inbox within the project. In this example, we'll use `inbox@example.com` as the inbox email address.

> Note: The email domain must belong to one of the platform's allowed domains.

```shell
curl -X POST http://localhost:8080/api/projects/1/inboxes \
  -H "x-api-key: REPLACE_WITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"email": "inbox@example.com"}'
```


***


### Sending an Email

Now that the inbox is ready, we can send a test email using any SMTP client. In this example, we'll use [swaks](https://www.jetmore.org/john/code/swaks/), a simple SMTP testing tool.

```shell
swaks --to inbox@example.com \
      --from sender@example.com \
      --server localhost:1025 \
      --header "Subject: Test Subject" \
      --body "This is a test email."
```

### Retrieving Received Messages

You can verify that the message was received using the API:

```shell
curl -X GET http://localhost:8080/api/projects/1/inboxes/1/messages \
  -H "x-api-key: REPLACE_WITH_API_KEY" \
  -H "Content-Type: application/json"
```

Sample response:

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

### Testing the Tag Feature

Inbox451 supports email tagging, which allows you to add dynamic tags to email addresses simulating multiple delivery addresses.

You can add a tag by appending a `.` followed by the tag to the local part of the email address (before the `@`). For example, sending an email to `inbox.kermit@example.com` will deliver it to the `inbox@example.com` inbox, but the original recipient address (inbox.kermit@example.com) will be preserved.

> **Why `.` instead of `+`?**
>
> Some production systems block the use of `+` in email addresses, often as a policy to discourage users from using aliases. For broader compatibility, Inbox451 uses `.` to separate tags.

#### Sending a Tagged Email

```shell
swaks --to inbox.kermit@example.com \
      --from sender@example.com \
      --server localhost:1025 \
      --header "Subject: Test Subject" \
      --body "This is a test email."
```

#### Verifying Tagged Email Delivery

Retrieve messages again to confirm that the tagged email has been delivered:

```shell
curl -X GET http://localhost:8080/api/projects/1/inboxes/1/messages \
  -H "x-api-key: REPLACE_WITH_API_KEY" \
  -H "Content-Type: application/json"
```
Sample response:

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
    },
    {
      "id": 2,
      "created_at": "2025-06-15T18:44:52.13803Z",
      "updated_at": "2025-06-15T18:44:52.13803Z",
      "inbox_id": 1,
      "sender": "sender@example.com",
      "receiver": "inbox.kermit@example.com",
      "subject": "Test Subject",
      "body": "This is a test email.\r\n\r\n\r\n",
      "is_read": false
    }
  ],
  "pagination": {
    "total": 2,
    "limit": 10,
    "offset": 0
  }
}
```

## Message Submission Agent (MSA)

Inbox451 SMTP Message Submission Agent `REQUIRES` [PLAIN](https://datatracker.ietf.org/doc/html/rfc4616) authentication.


```shell
swaks --to inbox.kermit@example.com \
      --from sender@example.com \
      --server localhost:587 \
      --header "Subject: Test Subject" \
      --body "This is a test email." \
      --auth PLAIN \
      --auth-user REPLACE_WITH_USERNAME \
      --auth-password REPLACE_WITH_API_KEY \
      --tls \
      --tls-allow-unauth
```

```text
<-  220 smtp.example.com ESMTP Service Ready
 -> EHLO smtp-example-com
<-  250-Hello lis-m0230
<-  250-PIPELINING
<-  250-8BITMIME
<-  250-ENHANCEDSTATUSCODES
<-  250-CHUNKING
<-  250-AUTH PLAIN
<-  250 SIZE
 -> AUTH PLAIN <redacted token>
<-  235 2.0.0 Authentication succeeded
 -> MAIL FROM:<sender@example.com>
<-  250 2.0.0 Roger, accepting mail from <sender@example.com>
 -> RCPT TO:<inbox.kermit@example.com>
<-  250 2.0.0 I'll make sure <inbox.kermit@example.com> gets this
 -> DATA
<-  354 Go ahead. End your data with <CR><LF>.<CR><LF>
 -> Date: Mon, 16 Jun 2025 11:05:14 +0100
 -> To: inbox.kermit@example.com
 -> From: sender@example.com
 -> Subject: Test Subject
 -> Message-Id: <20250616110514.066819@smtp-example-com>
 -> X-Mailer: swaks v20240103.0 jetmore.org/john/code/swaks/
 ->
 -> This is a test email.
 ->
 ->
 -> .
<-  250 2.0.0 OK: queued
 -> QUIT
<-  221 2.0.0 Bye
```


## TLS via SMTPLTS


