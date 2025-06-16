This document defines the internal structure and API representation of incoming email messages as processed by the service.

> Following RFC - https://datatracker.ietf.org/doc/html/rfc6854

The model includes:
- the extracted structured data from the raw message
- he evaluation outputs produced by processing rules (e.g: spam scoring, parsing)
- all fields necessary to enable downstream processing, storage, filtering, and display

```json
{
  "subject": "",
  "html": "",
  "text": "",
  "from": [],
  "to": [],
  "cc": [],
  "bcc": [],
  "reply_to": ""
  "headers": [],
  "spam_score": 0.0, 
  "spam_threshold": 5.0,
  "spam_action": "",
  "attachments": [ {"name", "id", "mimetype"}, "id" ]
}
```

| Field | Description |
|------------|-------------|
| subject| e-mail subject |
| html| e-mail subject |
| text| e-mail subject |
| from| e-mail sender |
| to| e-mail recipients  |
| cc| e-mail cc |
| bcc| e-mail bcc |
| headers | e-mail headers | 
| spam_score | email spam score |
| spam_threshold | at what value of the score we would considered the e-mail spam |
| spam_action| the action taken by the SMTP receiver, e.g: reject, accept, quarantine, etc |

- `spam_score`, `spam_threshold` and `spam_action` would require integration with a SPAM report tool

## Extended API features

### RAW

```
GET /api/messages/{id}.raw
Content-Type: text/plain
```

### Text

```
GET /api/messages/{id}.text
Content-Type: text/plain
```

### HTML content

```
GET /api/messages/{id}.html
Content-Type: text/html
```

### Attachments

```
GET /api/messages/{id}/attachments
```

```
GET /api/messages/{id}/attachments/{id}
```


### Can I Email

Can I Email (https://www.caniemail.com/) is a comprehensive database that tracks email client support for a wide range of HTML, CSS, and modern email features.



```
GET /api/messages/{id}/features
```

```json
{
  "message_id": "",
  "features": {
    "html_body": true,
    "plain_text_body": true,
    "css_inline_styles": true,
    "css_media_queries": false,
    "css_animations": false,
    "external_images": true,
    "embedded_images": true,
    "background_images": false,
    "web_fonts": false,
    "amp": false,
    "calendar_invite": false,
    "encrypted_pgp": false,
    "signed_s_mime": false
  },
  "evaluation": {
    "overall_complexity": "low",
    "potential_rendering_issues": [
      "CSS media queries not supported",
      "Background images not supported"
    ]
  },
  "reference": {
    "caniemail_version": "2025.06.16",
    "reference_url": "https://www.caniemail.com/features/"
  }
}
```

### Spam

### Security

dkim, spf, dmarc