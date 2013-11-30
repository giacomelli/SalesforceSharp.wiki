### Q. How to fix the "expired access/refresh token" error when I call client.Authenticate(authFlow)?
**A. If you are passing all need information to IAuthenticationFlow's implementation, maybe you are point to wrong end-point, see below:**
* Sandbox end-point: https://test.salesforce.com/services/oauth2/token
  * This end-point is available only for accounts that have purchased a sandbox. If you are using a Developer Edition Account you don't have access to this end-point, because the developer edition account can't be upgraded to production and should use the production end-point.
* Production end-point: https://login.salesforce.com/services/oauth2/token
  * This end-point is used for production or in case of Developer Edition Account has the same meaning of Sandbox end-point.

See more in http://wiki.developerforce.com/page/An_Introduction_to_Environments.