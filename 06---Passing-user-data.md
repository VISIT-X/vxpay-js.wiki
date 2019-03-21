In order to pass already filled-in user information to the signup form, just pass those as the `flowOptions` to the `VXPayJs` call. Please see below for a simple example:

```js
const flowOptions = {
    signupName: 'guestunique',
    signupPassword: 'mypwd',
    signupEmail: 'me@me.com'
};
vxpay.openSignup(flowOptions);
```

Those options would then be applied on the UI of the signup form:

![UI with options](https://github.com/VISIT-X/vxpay-js/raw/master/docs/signup-options.png)