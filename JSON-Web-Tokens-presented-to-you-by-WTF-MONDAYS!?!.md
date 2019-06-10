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


