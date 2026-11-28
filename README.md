# PRM Advanced

Branding and access controls for the panel.

- Logos and auth / user backgrounds
- Captcha (hCaptcha, reCAPTCHA v2, Turnstile) on login / reset / 2FA
- Session list and revoke on `/account`
- Panel IP firewall: ban list, panel whitelist, API whitelist (Wings `/api/remote` bypasses). Optional auto-ban after failed logins.

## Install

```bash
blueprint -install prmadvanched
```
