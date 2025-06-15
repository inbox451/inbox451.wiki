Inbox451 supports receiving e-mails from external sources acting as Mail Transfer Agent (MTA) and allows users to connect to it's SMTP server and send e-mails to the platform registered inboxes acting as Mail Submission Agent (MSA).


```shell
curl -X POST http://localhost:8080/api/projects \
  -H "x-api-key: REPLACE_WITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Project"}'
```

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