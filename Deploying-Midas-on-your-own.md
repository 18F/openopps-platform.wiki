

## Configuration variables

There are a few variables you can set to configure the application in various ways. Many of these have to do with the authentication process. Some of these configuration options are API specific, some are for the client and some span the application's stack. These variables are all set to `false` by default so the app will run even if you aren't using them.

* `validateDomains` - By setting this variable to be `true` you are requiring that users who register with the platform will have a whitelisted Federal domain for their email accounts. This white list can be found in `/config/domains.js`
* `requireAgency` - By setting this variable to be true you will require that users who sign up with a username/password combination (called the `local` strategy in the code) also provide an agency on registration.
* `requireLocation` - This functions in the same way as `requireAgency`, except that it will require new users who register with the `local` strategy to provide their location at the time of registration.