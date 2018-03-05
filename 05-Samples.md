Before the integration, please refer to [installation instructions](https://github.com/VISIT-X/vxpay-js/wiki/00---Gettings-started#installation) to download the library.

## Including in your bundle (single-page-apps example)

After the installation, just include the code in your app's code as usual:

```javascript
// load the lib
import { VXPay, VXPayConfig } from 'vxpay';

// apply config options
const config = new VXPayConfig();

// init the payment wrapper
const vxpay = new VXPay(config);

// open the login screen
vxpay.openLogin();
```
## Example integration

- Include the script with the load handler

```html
<script type="text/javascript" src="vxpay.min.js" async onload="__init()"></script>
```
- In the `__init()` function, you'll have access to exported objects:

```javascript
// build the config to init the payment frame
const config = new VX.VXPayConfig();
	  config.logging = true;
	  config.language = VX.VXPayLanguage.EN;
	  /** see below for the full list of config options */

// pass the config to the payment frame
vxpay = new VX.VXPay(config);
```

Please refer to [example folder](example/index.html) for fully featured example.