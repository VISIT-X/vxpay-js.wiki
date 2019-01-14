| Method | Return value | Additional info |
| ------ | ------------ | --------------- |
| `VXPay.openLogin` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Opens the paytour with login flow |
| `VXPay.openSignup` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Opens the paytour with registration flow |
| `VXPay.openSignupOrLogin` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Let the library decide if login or signup should be opened |
| `VXPay.resetPassword` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open reset password UI |
| `VXPay.lostPassword` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open lost password UI |
| `VXPay.openPayment` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open general payment UI |
| `VXPay.limitPayment` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open payment with limited options and a warning |
| `VXPay.changeCard` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | **Deprecated** |
| `VXPay.vipAbo` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open VIP Abo signup UI |
| `VXPay.vipAboTrial` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open VIP abo trial signup UI |
| `VXPay.premiumAbo` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open premium ABO (VX-TV) signup UI |
| `VXPay.openSettings` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open user account settings |
| `VXPay.openAVS` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open age verification UI |
| `VXPay.openPromoCode` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open _Enter promo code_ UI |
| `VXPay.openScratchCard` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open _Enter scratch card code_ UI |
| `VXPay.openOneClick` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open quick payment UI |
| `VXPay.openAutoReCharge` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open auto-recharge UI |
| `VXPay.openBalance` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Open _Pay open balance_ UI |
| `VXPay.hooks` | `Promise<`[VXPayPaymentHooksConfig](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay/Config/VXPayPaymentHooksConfig.js)`>` | See [hooks section](https://github.com/VISIT-X/vxpay-js/wiki/02---Hooks) |
| `VXPay.changeLanguage` | `Promise<`[VXPay](https://github.com/VISIT-X/vxpay-js/blob/master/src/VXPay.js)`>` | Change the payment/funnel UI language. Since `2.6.0-beta` |