<p align="center"><img src="images/banner-en.png" alt="Email MFA V2 for HostBill"></p>

# Email MFA V2 for HostBill: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Email sign-in codes for HostBill where a resend does not cancel the earlier code.

Download: [PowerPoint](email_mfa_v2-en.pptx) · [PDF](email_mfa_v2-en.pdf)

## The resend problem

| Before | With this project |
| --- | --- |
| Pressing resend cancels the code already on its way | Earlier codes stay valid until used or expired |
| Code length and lifetime are fixed | Both are settings, with sensible defaults |
| Support cannot tell which codes are active | A page lists active codes and can revoke them |

## What you get

<img src="images/features-en.png" alt="Several codes at once; Stored as SHA-256; Rate limit; Separate purposes; Audit fields; API">

## A sign-in with a code

<img src="images/flow-en.png" alt="Send → Enter → Verify → Clean up">

## Inside the module

| Part | What it does |
| --- | --- |
| class.email_mfa_v2.php | Main class, extends HostBill's MFA base class |
| lib/code_manager.php | Issues, checks and revokes codes |
| api/ | Controller and UserApi routes over the same methods |
| cron/ | Hourly clean-up |
| templates/ | Setup, verify and manage screens, admin and client |
| lang/ | English and Vietnamese |

## Install

1. Copy the folder to includes/modules/Other/email_mfa_v2/
2. Install Email MFA V2 in Admin, Apps & Integrations, Modules
3. Set it as the default MFA method
4. Check that the hourly cron job runs

```bash
cp -r email_mfa_v2 <hostbill>/includes/modules/Other/

# install it in Admin, Apps & Integrations, Modules
# schedule the hourly clean-up: 0 * * * *

curl -X POST 'https://<hostbill>/?api=email_mfa_v2/send' \
  -d 'user_type=Client&user_id=42&purpose=login'

curl -X POST 'https://<hostbill>/?api=email_mfa_v2/verify' \
  -d 'user_type=Client&user_id=42&code=123456' 
```

## Security limits

- **Email is the second factor.** Whoever reads the mailbox can read the code
- **Several codes are valid at once.** A higher maximum gives a guesser more chances, keep it low
- **Verify does not log in.** The API returns a result, your client keeps the session

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](email_mfa_v2-en.pdf)
