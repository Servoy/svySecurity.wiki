**Available since v1.3.0**

Each tenant has it's own set of roles with associated permissions; different tenants can therefore have different set of roles granting different permissions. However is a common requirement for all tenants, or for a group of tenants, to share the same set of roles and associated permissions. In such scenario a Master tenant can be linked to multiple replicant tenants; any change to the Master tenant's roles and associated permissions will be propagated to all it's replicant tenants; the master and all it's replicant tenants will therefore share the same set of roles and associated permissions. 

Note that a replicant tenant should never modify independently it's roles and associated permissions, all changes should be done in the master tenant only.

**READ CAREFULLY** if you are using a master-replicant tenant setup you should never change roles and their assigned permission of a master tenant while the user is logged in. That's because any change will be applied only to the tenant of the logged user and will not be propagated to the replicant tenants.

## How does it work ?

Any time you create a new tenant _myReplicant_ you can decide to create it as a replicant of tenant _myMaster_ using the svySecurity APIs.

```
// create the tenant myMaster as replicant of existing tenant myReplicant
var master = scopes.svySecurity.getTenant("myMaster");
master.createSlave("myReplicant");
```

The replicant tenant created will have same roles, having same assigned permissions, of the master tenant.
Being a replicant it means that any change in the roles of the master tenant, like creating a new role or assigning permissions to an existing role or removing a role, will be propagated and applied to the replicant.