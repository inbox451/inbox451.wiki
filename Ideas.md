# Ideas Roadmap

## Version 1.0

* [x] Migrate Mux to Echo (https://github.com/labstack/echo)
* [ ] Web Interface
* [ ] Externalize SQL queries (https://github.com/knadh/goyesql)
* [ ] Migrate to SQLX to support postgres (https://github.com/jmoiron/sqlx + github.com/lib/pq)
* [x] Docker support
* [x] GoReleaser (Linux, Mac)
* [x] Integrate Emersion's Go-Message (github.com/emersion/go-message)
* [x] OIDC Support (github.com/coreos/go-oidc/ + golang.org/x/oauth2)
* [x] Database migration (https://github.com/knadh/listmonk/blob/master/internal/migrations/v4.0.0.go)
* [ ] Token: Encrypt Token at database level
* [ ] Token: Return partial token at database level: 3 chars, and last' 2 chars for example
* [ ] IMAP Support
* [ ] SMTP: Mail Transfer Agent (MTA) Support
* [ ] SMTP: Mail Submission Agent (MSA) Support
* [ ] Official Helm Chart for Inbox451
* [ ] Review License Model

## Version 2.0

* [ ] Webhooks support: New e-mails

## Backlog

* [ ] Testing: How to can we bootstrap the project, in order for it to be out of the box ready to used from a docker container?
* [ ] SaaS 
* [ ] UUID support instead of "int" for model id's?
* [ ] OIDC: Auto-provision on-off flag: right now we don't auto-provison
* [ ] Figure out a name!!!
* [ ] Packaging HTML file (as PoC for FE) - https://github.com/knadh/stuffbin
* [ ] Integrate EasyJSON to parse JSON (github.com/zerodha/easyjson)
* [ ] Integrate Pflag for command line flags (github.com/spf13/pflag)
* [ ] Web Sockets for Web Interface support for pulling new messages
* [ ] Message: Add SPAM report to e-mail message (see [Rspamd](https://rspamd.com), [spamassassin](https://spamassassin.apache.org), etc)
* [ ] Message: Add caniemail scoring to e-mail message - https://www.caniemail.com/
* [ ] Security: Spf, dkim support, dmark
* [ ] Message: detect broken links, spelling, and images in email content



