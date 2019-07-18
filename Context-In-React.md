# It's All In The Context

If I just say four twenty-one, folks may start thinking about an urban word related to a certain recreational and medicinal culture. If I say four twenty-one pm, folks will think it is 4:21 in the afternoon. See how context matters?

In React, context gives us a way to share values between components WITHOUT having to be so explicit - like passing a prop through every stinking level of the tree. Now before we start throwing context around all willy-nilly, let's talk about a few "Before Use" items.

# Before Use: Swear Allegiance to Spock

Just kidding. What I am getting at here is be logical in your use of context. Before you use context, know that it is useful for allowing _some_ data to be accessible by _many_ components at different nesting levels BUT context does make component reuse more challenging. That is a great thing to know! Sometimes it is just better to pass the component itself. 

# When To Use: Globally Friendly

This does not negate what I said above about using context sparingly. However, now let's talk about when to use it. Context is designed to share data that can be considered 'global' (versus local).  A good list to start with are things like:
        * authenticating a user
        * themes
        * preferred language
        * etc.

When you use context, it bypasses the need to pass props through intermediate elements.

