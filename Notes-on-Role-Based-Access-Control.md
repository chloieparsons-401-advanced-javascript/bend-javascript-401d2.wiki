# Role-Based Access Control
(by Udacity via YouTube)

## Sequence 
``` user --> role --> rights```
* User must be activated with one or more roles
* Roles are defined
* Roles give user specific access

``` myUser {
    name: {type: 'string', required: true},
    roles: {'create', 'read', 'update', 'delete'}

    myUser.Owner('create', 'read', 'update', 'delete')
    myUser.Reception('read')
```

In the very loose pseudocode above, you can see RBAC says the owner can create, read, update, and delete - say documents in our noSQL database - whereas the receptionist can only read documents.

* User authenticates themselves to the system
* User can activate one or more roles for themselves.

## Access Rights
* associated with the role, NOT the user

## RBAC Benefits
* Policy does not need updating when a certain person leaves the business
* New Employee should be able to activate their desired or required roles
* Damage containment: only the resources needed for that role should be available

## RBAC Custom roles
(f/Rackspace.com)

* Product:admin (access to full CRUD operations)
* Product:creator (access to CRU operations)
* Product:observer (access only to R operations)