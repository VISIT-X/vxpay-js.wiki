| Name | Type | Sample values or constants | Additional info |
| ---- | ------------ | ----- | --------------- |
| `logging` | `{Boolean}` | `true` or `false` | If the script should log actions, requests, responses, etc. |
| `language` | `{String}` | `VXPayLanguage.DE`, `VXPayLanguage.EN`, `VXPayLanguage.NL` | Localization of the UI. |
| `env` | `{String}` | `VXPayEnvironment.VXONE`, `VXPayEnvironment.VXONE_LP`, [etc.](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay/VXPayEnvironment.js#L24) | Current script environment. |
| `abgUrl` | `{String}` | `<valid URL string>` | Terms and conditions URL |
| `privacyUrl` | `{String}` | `<valid URL string>` | Privacy policy URL |
| `pfm` | `{Number}` | `<Integer>` | Target platform, ask your sales contact |
| `host` | `{Number}` | `<Integer>` | VX hostId, which is used to find a proper teaser |
| `wmId` | `{Number}` | `<Integer>` | Affiliate id, ask your sales contact |
| `token` | `{String}` | `TT_e42fb06d-dab4-4866-891c-cfea6b3c84fe` | Access Token - token from VXPay Api to be injected to PayTour |
| `promoCode` | `{String}` | `vip18superdeal` | Promocode with bonus to be granted after payment |
| `enableTab` | `{Boolean}` | `true` or `false` | States if the Paytour should be opened in a new tab/window. **Will be anabled automatically for mobile devices.** |
| `wmId` | `{String}` | ??? | Webmaster ID |
| `wmSubRef` | `{String}` | ??? | Webmaster sub-reference |
| `wmToken` | `{String}` | ??? | Webmaster token |
| `adtv` | `{String}` | ??? | @todo |
| `ruri` | `{String}` | ?`<valid URL string>`? | @todo |