## 18-Mar-18
*** JSON Web Token** 
  * What is it?
    * a compact, self-contained way to securely transmit information between parties as a JSON object
      * information can be digitally signed using a secret or public/private key that is secure
  * Uses
    * Authorization - Most Common - Single Sign On
      * user logged in - each request after includes JWT, gives user access to routes, services & resources w/ 
        token
    * Information Exchange
      * JWT good way to transmit information securely
*** JWT Structure**
  * Header
    * Algorithm and Type (example from https://jwt.io/introduction/)
     {
        "alg": "HS256",
        "typ": "JWT"
     }
  * Payload
    * Registered Claims - predefined claims - recommended
      * example: iss(issuer), exp(expiration time), sub(subject), aud(audience)
    * Public Claims - defined using IANA JSON Web Token Registry
      * Or URI that contains a collision resistant namespace
    * Private Claims
      * Custom claims - allows information sharing between parties that agree on using them - NOT registered or 
        public
  * Signature 
    * > The signature is used to verify the message wasn't changed along the way, and, in the case of tokens signed 
>       with a private key, it can also verify that the sender of the JWT is who it says it is.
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