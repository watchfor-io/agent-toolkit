# Mail monitors

Read each type with `get_monitor_types` before creating it; credentials
are write-only ([credentials.md](credentials.md)).

## `smtp` - mail server

Target: the mail hostname; the port goes in `config.port` (25, 465, 587).
Checks connect, banner, STARTTLS, certificate and, optionally, open relay
(`checkOpenRelay`), reverse DNS (`checkPtr`) and login (`username`,
`password`, `tlsMode` `starttls` / `implicit`). Default rules: Availability,
Open Relay Detected (critical), Certificate Expiring (< 14 days).

## `imap` / `pop3` - mailboxes

Target: the mail hostname. `port`, `tlsMode` (`implicit` default,
`starttls`, `none`), `verifyTls`, `username`, `password`. IMAP also reads
the `mailbox` (default `INBOX`), folders, unseen count and quota
(`metrics['imap.quota_used_pct']` for "mailbox almost full"); both read
`newest_message_age_s` (`checkNewestAge`) for "mail stopped arriving".
Default rules: Availability, Certificate Expiring.

## `email_roundtrip` - does mail actually arrive

Sends a test message over SMTP submission and finds it in a mailbox over
IMAP or POP3: delivery time, inbox vs spam, SPF/DKIM/DMARC results, spam
score, relay hops; deletes it afterwards (`deleteAfter`). Target: the
sending server. Needs `smtpUsername`/`smtpPassword`, `fromAddress`,
`toAddress`, `receiveHost` and receive credentials (or
`receiveSameCredentials`). Default rules: Availability, Message Not
Delivered (critical), Landed in Spam (warning). Higher plans only - check
`get_plan`.

## `email_policy` - SPF, DMARC, DKIM

Target: the domain. `checkSpf`, `checkDmarc`, `checkDkim`, `dkimSelectors`
(DKIM needs the selector names). Default rules: SPF Record Missing, DMARC
Record Missing (critical). Also `metrics['spf.too_many_lookups']`,
`metrics['dmarc.policy']`.

## One-off checks

`run_diagnostic` with `mail-server-check` (A+ to F per MX, submission,
IMAP and POP3 service), `smtp-test`, `email-health` (SPF/DKIM/DMARC) or
`blacklist` (`watchfor-diagnostics`).
