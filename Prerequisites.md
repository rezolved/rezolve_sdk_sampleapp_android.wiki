Rezolve is utilizing a server-to-server JWT authentication system, conformant with the https://tools.ietf.org/html/rfc7519 standard. If you are not familar with JSON Web Tokens, the site https://jwt.io/ provides an excellent primer on the use of JWTs, as well as links to various JWT libraries you can utilize.

Rezolve expects the primary authentication of users will happen outside the SDK. Thus, exactly how you implement authentication in your app will depend on your existing auth system. In the server-to-server realm, however, there is only one instance in which your authentication server must interact with the Rezolve server.

After that, whether or not the SDK can talk to Rezolve depends on supplying a valid JWT to the SDK from your auth system.

When the Partner creates a new user on their auth server, or wishes to associate an existing user with Rezolve for the first time, the partner must generate the Registration JWT, and then POST it to the /api/v1/authentication/register endpoint. The Rezolve server will validate the JWT, create a new user, create the user's public/private key pair, and return to you the Rezolve EntityId.

When a user logs in to your auth system, generate a new Login JWT and supply to CreateSession in the SDK. As long as the JWT is valid, the SDK can talk to Rezolve. A method is suggested below for smoothly handling JWT timeouts without interrupting the SDK session.

## Terminology
| Term | Definition |
|---|---|
|partner_id|A numerical id you are assigned by Rezolve. Usually a 2-4 digit integer.|
|partner_api_key|The API key you are assigned by Rezolve. 36 characters including dashes.|
|partner_auth_key|The Auth key you are assigned by Rezolve. This plays the role of the JWT Secret. The partner_auth_key is typically a ~90 character hash.|
|JWT token|A JSON Web Token, consisting of a header, payload, and signature. The header and signature are signed with the parther_auth_key, above. It is used as a bearer token when communicating with the Rezolve server.|
|accessToken|In the IOS and Android code samples, the accessToken is the JWT Token you generated.|
|deviceId|An id that is randomly generated upon app install and stored. This id is placed in both the JWT payload and x-header sent by the SDK. The Rezolve server checks that these values match to deter request origin spoofing. All calls except Registration calls require this.|

## JWT Flow
![JWT Flow](https://docs.rezolve.com/docs/android/images/wsd-jwt-flow.png)

## Create the Registration JWT
> :information_source:  **Note:** For testing via cURL or Postman without a server-side JWT library, you can use [https://jwt.io/#debugger](https://jwt.io/#debugger) to generate valid JWT tokens.
> 
> Use [https://www.epochconverter.com/](https://www.epochconverter.com/) to generate the token expiration in Epoch time.
> 
> [Click here for screenshots showing registration using jwt.io and Postman.](https://docs.rezolve.com/docs/android/images/postman-example.zip)

# Requirements
You must possess:
|field|description|example|
|---|---|---|
|partner_id|The numerical id you are assigned by Rezolve|317|
|partner_api_key|The API key you are assigned by Rezolve|a1b2c3d4-e5f6-g7h8-i9j0-a1b2c3d4e5f6|
|partner_auth_key|The Auth key you are assigned by Rezolve|qwer+4ty ... JYG6XavJg== (approx 90 characters)|

# JWT Header
|key|value|notes|
|---|---|---|
|alg|HS512|algorithm, HMAC SHA-512|
|typ|JWT|type|

# JWT Payload
|key|value|notes|
|---|---|---|
|rezolve_entity_id|:NONE:|use :NONE: when registering|
|partner_entity_id|your_user_id|The unique identifier for your user record. This may be a numerical id, or an identifying string such as email address.|
|exp|1520869470|Expiration, as a unix timestamp integer. Set the expiration value to a small number, now() + 30 minutes or less.|
