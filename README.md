# Email Verifier - Bulk SMTP, Catch-All, Disposable & Role Check

Verify email lists without sending a message: syntax, MX, a real SMTP mailbox check, catch-all domains, disposable and role addresses, provider (Gmail, Outlook, Yahoo...) and typo fix. Yahoo/Outlook by account lookup. Pay per email checked; syntax errors are free.

**[Run it on Apify](https://apify.com/pomlabs/email-verifier?utm_source=github&utm_medium=readme&utm_campaign=email-verifier)**: no install, free credit on a new Apify account.

Clean an email list **without sending a single email**. For each address you get a clear status (`valid`, `invalid`, `catch_all`, `unknown`, `disposable` or `role`), the reason, the mail server's own reply (code and text), the provider (Gmail, Google Workspace, Outlook/Hotmail, Microsoft 365, Yahoo...) and how long the check took.

**You pay per email checked**, `unknown` included (the DNS and SMTP checks were made). Syntax errors are free, and so are the emails we could not check because our SMTP exit was down (reason `proxy_error` or `no_smtp_exit`).

## What makes it different

- **Real mailbox check over SMTP.** The Actor talks to the domain's mail server up to `RCPT TO` and stops there (`RSET`/`QUIT`, never `DATA`), so nothing is sent.
- **Yahoo and Outlook/Hotmail are checked properly.** Yahoo's mail server accepts every address, and Outlook.com/Hotmail sometimes accepts addresses that do not exist, so a plain SMTP check says "valid" for fake addresses there. This Actor asks the providers' own account lookup instead (Yahoo sign-up check for `@yahoo.com`, Microsoft sign-in lookup for Outlook, Hotmail, Live and Microsoft 365 company domains).
- **Catch-all domains are detected** with one random address per domain; their addresses come back as `catch_all`, not as `valid`.
- **Disposable domains** from the open list at [github.com/disposable-email-domains](https://github.com/disposable-email-domains/disposable-email-domains) (10,000+ domains, refreshed at every run).
- **Role addresses** (info@, contact@, sales@, contato@, vendas@...) are flagged.
- **Typo suggestions:** `john@gmial.com` gets `didYouMean: john@gmail.com`.
- **Polite to mail servers:** one connection at a time per provider, a pause between connections, up to 20 recipients per connection, MX cache, and a single retry for greylisted or timed-out addresses.

## Status values

| Status | Meaning | Charged |
|---|---|---|
| `valid` | The mailbox exists | yes |
| `invalid` | Bad domain, no mail server, or the server/provider says the mailbox does not exist, is disabled or full | yes (syntax errors are free) |
| `catch_all` | The domain accepts any address, so this one cannot be confirmed | yes |
| `disposable` | Temporary/throwaway email domain | yes |
| `role` | The mailbox exists but it is a group address (info@, support@...) | yes |
| `unknown` | The server did not confirm or deny (timeout, greylisting, anti-spam block), or our SMTP exit was down | yes (free when our SMTP exit was down: reason `proxy_error` or `no_smtp_exit`) |

## Input

| Field | Type | Description |
|---|---|---|
| `emails` | array of strings | One email per line, thousands are fine. Commas, semicolons, `<brackets>` and `mailto:` are cleaned; duplicates are checked once |
| `smtpCheck` | boolean | Check the mailbox on the mail server. Off = syntax + MX + disposable + role only. Default `true` |
| `checkCatchAll` | boolean | Detect catch-all domains. Default `true` |
| `greylistRetrySeconds` | integer | Retry greylisted / timed-out emails once after this wait (0 = no retry). Default `60` |
| `timeoutSeconds` | integer | Wait per mail server answer. Default `12` |

```json
{"emails": ["jane.doe@example.com", "someone@outlook.com", "sales@example.com"], "greylistRetrySeconds": 60}
```

## Output

```json
{
  "email": "zqnchdhsgmg.naoexiste@gmail.com",
  "status": "invalid",
  "reason": "mailbox_not_found",
  "reasonText": "The mail server says this mailbox does not exist",
  "isValidSyntax": true,
  "localPart": "zqnchdhsgmg.naoexiste",
  "domain": "gmail.com",
  "mxFound": true,
  "mxHosts": ["gmail-smtp-in.l.google.com", "alt1.gmail-smtp-in.l.google.com", "alt2.gmail-smtp-in.l.google.com"],
  "provider": "Gmail",
  "isFreeProvider": true,
  "isDisposable": false,
  "isRole": false,
  "isCatchAll": false,
  "smtpCode": 550,
  "smtpEnhancedCode": "5.1.1",
  "smtpMessage": "5.1.1 The email account that you tried to reach does not exist. ...",
  "didYouMean": null,
  "checkMs": 301,
  "checkedAt": "2026-11-23T21:55:31Z"
}
```

`reason` values: `mailbox_exists`, `mailbox_not_found`, `mailbox_disabled`, `mailbox_full`, `mailbox_rejected`, `catch_all_domain`, `disposable_domain`, `role_address`, `invalid_syntax`, `domain_not_found`, `no_mx`, `null_mx`, `smtp_blocked`, `smtp_timeout`, `smtp_unreachable`, `greylisted`, `temporary_error`, `proxy_error`, `microsoft_unconfirmed`, `no_smtp_exit`, `dns_error`, `smtp_check_off`.

## Pricing

| Event | Free plan | Bronze | Silver | Gold and up |
|---|---|---|---|---|
| Email checked | $0.00085 | $0.00075 | $0.0007 | $0.0006 |

Every email checked is charged, `unknown` included. Free: syntax errors, and emails we could not check because our SMTP exit was down (reason `proxy_error` or `no_smtp_exit`). Set a maximum cost per run and the Actor stops cleanly.

## FAQ

**Does it send emails?** No. The conversation ends at `RCPT TO`; `DATA` is never sent.

**Why are some results `unknown`?** Some servers greylist, rate-limit or refuse verification connections. Those are retried once and, if still unanswered, returned as `unknown` (charged like any checked email).

**What is a catch-all domain?** A domain that accepts mail for every address (Google itself does this on google.com). The server cannot tell you whether a specific person exists there.

**Is it legal?** Web scraping is legal if you are extracting publicly available data. It uses public DNS records, the standard SMTP conversation every mail server offers, and the public sign-in/sign-up lookups of Yahoo and Microsoft. You are responsible for how you use the results.

---

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~email-verifier/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"emails": ["pomexplica@gmail.com", "zz9q8w7e6r5t4y3u2i1o0p@gmail.com", "contact@mailinator.com"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/email-verifier").call(run_input={"emails": ["pomexplica@gmail.com", "zz9q8w7e6r5t4y3u2i1o0p@gmail.com", "contact@mailinator.com"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add email-verifier "https://mcp.apify.com?tools=pomlabs/email-verifier" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=email-verifier)
