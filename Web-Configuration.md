In the following you can see a screenshot of the configuration form of PrOfESSOS. 

![professos_web_config](https://cloud.githubusercontent.com/assets/154311/16870041/f1a5bf9c-4a7f-11e6-8c01-d96767428ff5.png)

In the top of the picture, the OP Parameters are displayed. The values are

1. `Test ID` of the current test session
2. `Honest | Evil OP Identity`, the base URL, which is also the issuer string, of the honest and evil OP


In the lower part of the picture, the Client Parameters can be entered by the tester. They define where the Client is located , how the authentication can be triggered, and how the result of the authentication can be evaluated.

1. `Login-Site URL` names the URL of the entry point of the Client where the authentication can be triggered by e.g. a link or a form.
2. `Input-Field Name` names the input field for the user identity in the form triggering the authentication process. This field is optional and when it is present the learn process tries to build a `Selenium Script` to fill the value in the tests. If the value is not given, PrOfESSOS tries to guess a few names of input fields.
3. `Selenium Script` is a Javascript fragment used to fill the input field for the user identity (see `Input-Field Name`). PrOfESSOS tries to determine this script automatically, but for special cases it can be entered here manually. It is possible to use parameters and context values of the test session such as `$step["browser.input.op_url"]` for the identifier of the OP.
4. `Success URL` names the URL which is opened when the user authenticates successfully. This value is determined automatically at the end of the learning phase.
5. `Honest | Evil User Needle` is a string which appears on the Client after a successful login and identifies the user. The values must somehow reflect to which OP the user belongs, so that PrOfESSOS can differentiate between a successful and a failed attack.
6. `User Profile URL` is a seperate page on the Client which contains the needle values. This is needed in case the `Success URL` does not contain the needle values directly.

For example values go to the [demo page](https://openid.sso-security.de/rp-verifier.html), load the demo config and execute the learn phase.


TODO
