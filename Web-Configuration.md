In the following you can see a screenshot of the configuration form of PrOfESSOS. 

![professos_web_config](https://cloud.githubusercontent.com/assets/1998723/16867819/5ae4e57a-4a74-11e6-8869-406e1b96cf9d.png)

In the top of the picture, the OP Parameters are displayed. The values are
1. `Test ID` of the current test session
2. `Honest | Evil OP Identity`, the base URL, which is also the issuer string, of the honest and evil OP

In the lower part of the picture, the Client Parameters can be entered by the tester. They define where the Client is located , how the authentication can be triggered, and how the result of the authentication can be evaluated.
1. `Login-Site URL` names the URL of the entry point of the Client where the authentication can be triggered by e.g. a link or a form.
2. `Input-Field Name` names the input field for the user identity in the form triggering the authentication process. This field is optional and when it is present the learn process tries to build a `Selenium Script` to fill the value in the tests. If the value is not given, PrOfESSOS tries to guess a few names of input fields.
3. `Selenium Script` is a Javascript fragment used to fill the input field for the user identity (see `Input-Field Name`). PrOfESSOS tries to determine this script automatically, but for special cases it can be entered here manually.

TODO
