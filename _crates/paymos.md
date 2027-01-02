---
layout: crate
crate: "paymos"
authors: ["Paymos Labs"]
maintainers: ["Alex Volkov <alex@paymos.io>"]
licenses: ["MIT"]
websites: ["https://paymos.io/docs/server-sdks"]
tags: ["payments",
"crypto",
"stablecoins",
"webhooks",
"hmac"]
version: "1.0.0"
short_description: "Zero-dependency Ada SDK for Paymos crypto payments & webhook signing"
dependencies: [{crate: "gnat", version: ">=13"}]
configuration_variables: []
configuration_values: []

---
Official zero-dependency Ada 2012/2022 SDK for Paymos, a custodial crypto
payment processor supporting 4 stablecoins (USDT, USDC, USD1, DAI) and
gold-backed XAUT across 13 mainnet deposit networks (11 withdrawal networks;
NEAR and SUI are deposit-only).

Provides pure Ada FIPS 180-4 SHA-256, RFC 2104 HMAC-SHA256, RFC 4648 Base64,
constant-time byte comparison, canonical Merchant API v1 request signing,
fail-closed constant-time offline X-Webhook-Signature verification with secret
rotation, strict Hosted Checkout URL validation, linear-time O(N) secret
redaction, and the canonical Paymos asset, network, invoice, webhook, and
45 ISO 4217 fiat currency catalog.


