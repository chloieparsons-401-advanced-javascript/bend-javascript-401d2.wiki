# SQL or NoSQL?

* SQL is not a database in and of itself. It is an acronym for "Structured Query Language."
* SQL has a bunch of commands that one can combine to access and manipulate the database.
* SQL is structured for relational databases, like tables, and requires a very clear schema.
* SQL has like a stalker obsession with normalization. 
* SQL is super relational.

# NoSQL & MongoDB Go On A Date

* NoSQL is not monogamous - it dates other DBs and generally avoids relations (though you can make one happen).
* NoSQL has databases with collections **instead** of tables.
* NoSQL collections hold documents and their schemas may differ.
* NoSQL is ###super flexible.

* MongoDB is from the word "Humongous" because it handles huge amounts of data in a very efficient way. 
* MongoDB stores data in a flexible, JSON-like document.
* MongoDB's document model maps to the objects in the application's code.
* MongoDB has powerful ways to access and analyze data.

This is a snippet of Mongo array indexing code: 
```db.user.drop();

db.user.save( { name : "eliot" , 
                tags : [ 
                    { tag : "a" , added : new Date() } , 
                    { tag : "b" , added : new Date() } 
                ]
              } );


db.user.save( { name : "sara" , 
                tags : [ 
                    { tag : "a" , added : new Date() } , 
                    { tag : "c" , added : new Date() } 
                ]
              } );

db.user.ensureIndex( { "tags.tag" : 1 } );

print( db.user.find( { "tags.tag" : "a" } ).toArray().tojson( "\n" ) );
print( tojson( db.user.find( { "tags.tag" : "a" } ).explain() ) );
```
