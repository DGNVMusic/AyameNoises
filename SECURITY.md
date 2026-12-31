# Security policy

## Report a problem

Please report security problems privately, not in a public issue:

1. Open the [private report form](https://github.com/DGNVMusic/AyameNoises/security/advisories/new). You can also find it in this repository's **Security and quality** tab, under **Report a vulnerability**.
2. Describe what you found, how to reproduce it, and what someone could do with it.
3. Include your extension version and your Chrome version.

I'll reply as soon as I can.

## Supported versions

Only the latest version on the [Chrome Web Store](https://chrome.google.com/webstore/detail/ayame-noises/adjgpdjmlhloeacjfandkafohmcdhfpm) gets security fixes. Chrome updates extensions automatically, so you normally don't need to do anything.

## What should always be true

If you can break any of these, please report it:

- The extension asks for no permissions and can't see the pages you visit.
- Websites can't open the popup, read the extension's files or send it messages.
- The popup only runs code that comes with the extension.
- From version 1.3 on, the popup loads nothing from the internet.

`public_key.pem` is a public key and is safe to share, so there's no need to report it.
