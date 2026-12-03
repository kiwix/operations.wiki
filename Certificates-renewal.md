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

## Apple Pay Payment Processing

For Apple Pay, via Stripe, expires after about 2years.

1. Go to [Stripe's Apple Pay Settings (configure iOS certificates)](https://dashboard.stripe.com/acct_1D6fYvFwbeEkT850/settings/payments/apple_pay)
1. Add new application
1. Download the generated CSR file and click continue in the popup
1. As instructed by the popup, go to [Apple Certificates](https://developer.apple.com/account/resources/certificates/add) and Add one
1. Select Apple Pay Payment Processing Certificate then pick the merchant then choose again to create an Apple Pay Payment Processing Certificate
1. Upload the CSR downloaded from Stripe
1. Download the generated Certificate from Apple
1. Upload it to the Stripe wizard popup and confirm
1. Go back to the certificate on Apple and choose to Activate.

