- [Apple](https://github.com/kiwix/kiwix-apple/wiki/Certificates-renewal) ones for macOS/iOS apps.

## Apple Merchant domains

For Apple Pay and/or the donations on apple platforms, we have apple-issued certificates that need to be periodically refreshed.

Apple send “Your domain will expire soon.” emails to us when a certificate is about to expire.

<img width="851" height="875" alt="image" src="https://github.com/user-attachments/assets/3c68baf4-37f3-44e5-8c64-d37f89ab1ef9" />

### Renewing step

1. Connect to Kiwix org in Apple Developer
1. Go to [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/certificates/list)
1. Select [Identifiers](https://developer.apple.com/account/resources/certificates/list) in sidebar
1. Use filter selector on top-right to choose *Merchant IDs*
1. Select the [Kiwix reader donations](https://developer.apple.com/account/resources/identifiers/merchant/edit/8YGBK8P883/merchant.org.kiwix.apple) one.
1. Expiration dates are visible on this page, along with domain names.

Both Apple Pay Payment Processing Certificate and Merchant Domains for `api.donation.kiwix.org` are handled in secrets in the kube (`donations` namespace).

Merchant Domains for `kiwix.org` is a file to store on website:

1. Click verify
1. Download the new certificate
1. Upload it to kiwix.org website via SCP to `GET/wordpress/.well-know/` (overwrite)

> [!NOTE]
> It's only valid for 2 months! Apple still sends email 30d, 14d, 7d and 3d before expiration.