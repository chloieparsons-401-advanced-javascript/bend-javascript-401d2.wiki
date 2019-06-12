# How the Heck Do JSON Web Tokens Work?

On WTF Mondays?!? we discussed what a JSON web token is. Today, we will discuss how the heck these tokens work and why on earth we should use them. If you can't take my word for what I think below, then feel free to checkout the JSON documentation. You found this page, I am sure you can find that documentation too. Go you!

As we know, a JSON web token is a credential and as such we must be very careful to prevent security issues. Think of this as the armored transport for the money transfer from business to bank. If that doesn't fly then think of JSON web tokens as the secret passphrase into a secret society with a secret map not to be identified as the Illuminati.

## Authorization & Bearer

Yep you guessed it. JSON Web tokens work through a process using Authorization and Bearer. Whenever the user wants access to a protected environment, they first have to send the JSON Web Token (JWT, for short). This most often appear in the Authorization header and the Bearer schema. Like this:

```
Authorization: Bearer <token>
```

Sometimes this is a stateless server and it doesn't know or care how many JSON Web Tokens are out there and active. Its routes are protected and will check for a valid JWT using the Authorization header. If it exists, then the user gains entry to the protected environment. If you haven't noticed JWT and how it works is very much like a game where there is a castle surrounded by a gated wall. The gatekeeper _only_ allows people into the castle that present the right authorization papers and bears gifts to the king under the direction of His Highness' Great Schema.

Here is a step by step process of how JWT do their thing:

  1. The app or client requests authorization to the server. 
  2. When the authorization is granted, the server returns an access token to the app.
  3. The app uses the access token to access a protected environment (like an API).


## So WHY Should JSON Web Tokens Be Used?

* Less verbose than XML
* More compact (when encoded) than Security Assertion Markup Language Tokens (SAML)
* More secure
  - public/private key pairs in the form of a X.509 certificate for signing
* Reduced security holes 
* Scaled for the internet
