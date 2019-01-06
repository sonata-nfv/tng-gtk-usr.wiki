This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-gtk-usr`](https://github.com/sonata-nfv/tng-gtk-usr) repository.

# Context
These are the operations for the Roles of the tng-gtk-usr

## tng-gtk-usr/roles

* GET

This gives the list of all roles

* POST

Register a new role

```
    {
        "role":"customer",
        "description":"customer profile desc"
    }
```

## tng-gtk-usr/roles/:role

* DELETE

Delete this ':role' from the roles table.


