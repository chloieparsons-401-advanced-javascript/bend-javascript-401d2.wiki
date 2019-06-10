# What the heck are JSON Web Tokens?

Are they those gold coins prevalent in so many game environments? Are they those spider web egg sac looking things that get stuck in unlikely corners? Alas, no, neither of these are JSON Web Tokens.

JSON Web Tokens are a standard that define a compact, self-contained method for JSON objects to be securely transmitted. With a digital signature, the information can be verified and trusted. What does this digital signature look like? Well the signature can be signed using a secret or a public/private key pair using RSA or ECDSA.

## Signed Tokens

Signed tokens verify the integrity of the claims within the JSON Web Token. Encrypted tokens hide the claims.

## When should you use JWT (shorthand for JSON Web Tokens, why write more when you can write less)?
* Authorization
* Information Exchange

## What does JWT structure even look like?
```xxx.yyy.zzz```
x = header
y = payload
z = signature
(in compact form)

Otherwise, X =

```{
  "alg": "HS256",
  "typ": "JWT"
}
```
where "alg" is the signing algorithm being used and "typ" is the type of token;

Yet, Y =

```{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```
where the claims (about the entity, i.e. the user, and other data) are contained. It is good to know there are 3 types of claims if you plan on writing JTW code.

1. Registered Claims: predefined, not mandatory but recommended; a set of useful, interoperable claims
   * iss (issuer)
   * exp (expiration time, can't let the authorization last forever, the message must self-destruct in T-exp)
   * sub (subject)
   * aud (audience)
   * and more, see https://tools.ietf.org/html/rfc7519#section-4.1
   * and **only 3 char long** _because JWT is meant to be compact_!!!

2. Public Claims: defined at will by JWT users, but with this caveat "defined in the IANA JSON Web Token Registry or be defined as a URI that contains a collision resistant namespace."

3. Private Claims: custom claims agreed upon between parties and are neither registered or public. A secret handshake if you will.

Lastly, we have Z = 

```HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)
```
A signature has an encoded header, the encoded payload, a (shhh!) secret, the header algorithm, and a signature. The signature proves the message wasn't changed in transmission or delivery and if it was signed with a pricate key, can verify the JWT sender is who they say they are.