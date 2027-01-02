---
layout: crate
crate: "stablecoin_hot_submit"
authors: ["stablecoin.hot"]
maintainers: ["stablecoin.hot <support@stablecoin.hot>"]
licenses: ["MIT"]
websites: ["https://github.com/payzum-hq/stablecoin-hot-sdks"]
tags: ["stablecoin",
"directory",
"payments",
"submit",
"sdk"]
version: "0.1.0"
short_description: "Submit listings to stablecoin.hot using an API token"
dependencies: [{crate: "curl", version: "*"}]
configuration_variables: []
configuration_values: []

---
Ada client for POST https://stablecoin.hot/api/v1/submit with
`Authorization: Bearer <token>`. HTTPS goes through the system curl executable.

- Homepage: https://stablecoin.hot
- Source: https://github.com/payzum-hq/stablecoin-hot-sdks


