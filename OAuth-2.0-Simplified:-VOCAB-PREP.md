**OAuth 2.0 Simplified VOCAB Prep**

This is a vocab list to study for a a personal test on OAuth 2.0 terms.

* ## Roles
  - Roles are Client, Resource Server, Authorization Server, Resource Owner

* #### Client: 
  - 3rd party application trying to get access to the user's account
* #### API: 
  - the resource server is the API server used to access the user's information
* #### Authorization Server: 
  - Presents the interface where the user approves/denies the request
  - Small Projects - this may be the same server as the API server
  - Large Projects - this authorization server is built as a separate component

* ## Creating an App
  - First, register a new app with the services (app name, website, logo, etc.)
  - Second, register a redirect URI to be used for redirecting users
  - BAM! You started the OAuth process

* #### Redirect URIs: 
  - Service only redirects users to a _registered_ URI to prevent some attacks
  - Must be a "HTTPS"
  - HTTPS prevents tokens from being stolen by space pirates (or other nefarious creatures)
* #### Client ID and Secret: 
  - You know you did it right when you receive your client ID and client secret
  - Client ID = Public Information
  - Client secret = SECRET (enough said, know the secret handshake and get in the club, don't know 
    it and denied access, share with a non-member and be banned for life)

* ## Authorization
  - First, get authorization from the user
  - Second, know the grant types:
     - Authorization Code
     - Password
     - Client Credentials
     - Implicit
