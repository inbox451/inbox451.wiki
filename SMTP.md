Inbox451 supports receiving e-mails from external sources acting as Mail Transfer Agent (MTA) and allows users to connect to it's SMTP server and send e-mails to the platform registered inboxes acting as Mail Submission Agent (MSA).


```shell
curl -X POST http://localhost:8080/api/projects \
  -u "username:password"
  -H "Content-Type: application/json" \
  -d '{"name": "Test Project"}'
```

```shell
curl -X POST http://localhost:8080/api/projects/1/inboxes \
  -u "username:password"
  -H "Content-Type: application/json" \
  -d '{"email": "inbox@example.com"}'
```