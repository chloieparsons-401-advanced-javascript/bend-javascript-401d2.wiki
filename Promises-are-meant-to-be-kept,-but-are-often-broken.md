 A promise says, "I got your request. Let me take care of these customers (demands) and then I will get to you." We may be gotten to a little bit later, a lot bit later, or - unfortunately - never at all.

The promise can be pending, resolved, or rejected. The promise is a trust - you trust that X will happen if Y condition is met. The promise wraps these in a veil of trust. However, trust can be broken just a promises can be broken. Let's define Promise Trust:

**Calling Too Early**
Promises cannot be called too early by definition. The callback is always, forever, into infinity called asynchronously.

**Calling Too Late**
Promises cannot be called too late either. 

**Never Calling**
So far, Promises sound like they take bad-boyfriend metaphors and through them out the window. First, nothing  - not even a JavaScript error - can prevent a Promise from notifying you of its resolution if it is resolved. If it is not resolved, Promises use a 'race' to get a call.

**Calling Too Few or Too Many Times**
Unlike a teenager and not like a toddler, Promises cannot call too few times (unless zero, which means it was never promised to call anyhow) and it cannot call too many times - unless you ask it to call you like an audio file stuck on repeat repeat repeat repeat repeat. You get the idea.