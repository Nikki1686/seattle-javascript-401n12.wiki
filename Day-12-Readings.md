## 16-Mar-18
* OAuth2 
  * Register App
  * Redirect users to a registered URI - HTTP redirect URIs must be protected with TLS security
  * After registering your app, you will receive a client ID and a client secret. The client ID is considered public information, and is used to build login URLs
* Authorization
  * Get Authorization from user
    * Authorization Code
    * Password
    * Client credentials
    * Implicit
* Web Server Apps
  * Login Link
    * response_type=code
    * client_id 
    * redirect_uri
    * scope
    * state
    * code
    * state
* Token Exchange
  * grant_type=authorization_code
  * code=AUTH_CODE_HERE
  * redirect_uri=REDIRECT_URI
  * client_id=CLIENT_ID
  * client_secret=CLIENT_SECRET