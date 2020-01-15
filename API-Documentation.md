## Classes

<dl>
<dt><a href="#Permission">Permission</a></dt>
<dd><p>Represents a security permission in the system. Mapped internally to a Servoy security group which must be defined.</p>
</dd>
<dt><a href="#Role">Role</a></dt>
<dd><p>Security role which can have <a href="#User">user</a> members and can be granted <a href="#Permission">permissions</a>.</p>
</dd>
<dt><a href="#Session">Session</a></dt>
<dd><p>Security application session created by a <a href="#User">User</a> which starts when the user <a href="#login">logs in</a> and ends when the user <a href="#logout">logs out</a>.</p>
</dd>
<dt><a href="#Tenant">Tenant</a></dt>
<dd><p>Tenant account which is used to segregate all data. <a href="#User">Users</a> and <a href="#Role">Roles</a> belong to a Tenant.</p>
</dd>
<dt><a href="#User">User</a></dt>
<dd><p>Application user account associated with a <a href="#Tenant">Tenant</a>. Security <a href="#Permission">Permissions</a> are granted to users through their <a href="#Role">Role</a> membership.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#changeExternalDBTransactionSupportFlag">changeExternalDBTransactionSupportFlag(mustSupportExternalTransactions)</a></dt>
<dd><p>Use this method to change the behavior of the svySecurity module with respect
to DB transactions.</p>
<p>If the flag is set to false (default) then when saving or deleting security-related records
if an external DB transaction is detected the operation will fail.
If the flag is set to true then when saving or deleting security-related records the
module will start/commit a DB transaction only if an external DB transaction
is not detected. On exceptions any DB transaction will be rolled back
regardless if it is started internally or externally (exceptions will be propagated
to the external transaction so callers will be able to react on them accordingly)</p>
</dd>
<dt><a href="#cloneTenant">cloneTenant(tenantToClone, name, [makeSlave])</a> ⇒ <code><a href="#Tenant">Tenant</a></code></dt>
<dd><p>Creates and returns a new tenant with the specified name as a clone of the given tenant.
The names of tenants must be unique in the system.
The cloned tenant has the same roles and role permissions as the original.
When makeSlave is true, the newly created clone will be a slave of the tenant to clone,
inheriting all role / permission changes made to the master.
<br/>
<b>WARNING</b>: Cannot call this function when logged in as an user.</p>
</dd>
<dt><a href="#consumeAccessToken">consumeAccessToken(token)</a> ⇒ <code><a href="#User">User</a></code></dt>
<dd><p>Consumes a secure-access token and returns the user associated with the token if a valid match was found.
Tokens may be used only once to identify a user.
Subsequent calls to consume the same token will fail.
Secure-access tokens are created with <a href="#User+generateAccessToken">generateAccessToken</a></p>
</dd>
<dt><a href="#createTenant">createTenant(name)</a> ⇒ <code><a href="#Tenant">Tenant</a></code></dt>
<dd><p>Creates and returns a new tenant with the specified name.
The names of tenants must be unique in the system.</p>
</dd>
<dt><a href="#deleteTenant">deleteTenant(tenant)</a> ⇒ <code>Boolean</code></dt>
<dd><p>Immediately and permanently deletes the specified tenant and all records associated with it, including all users and roles.
Tenant will not be deleted if it has users with active sessions.
<br/>
If the deleted tenant is a Master tenant and is a slave of another master tenant, this operation will replace the master tenant of it&#39;s direct slaves with the master of the tenant that is deleted;
If the delated tenant is a Master tenant and has no Master tenant, this operation will remove the master from all it&#39;s direct slaves.</p>
</dd>
<dt><a href="#getActiveSessions">getActiveSessions()</a> ⇒ <code><a href="#Session">[ &#x27;Array&#x27; ].&lt;Session&gt;</a></code></dt>
<dd><p>Gets all active sessions for the application.</p>
</dd>
<dt><a href="#getPermission">getPermission(name)</a> ⇒ <code><a href="#Permission">Permission</a></code></dt>
<dd><p>Gets a permission by its unique permission name.</p>
</dd>
<dt><a href="#getPermissions">getPermissions()</a> ⇒ <code><a href="#Permission">[ &#x27;Array&#x27; ].&lt;Permission&gt;</a></code></dt>
<dd><p>Gets all permissions available in this application.</p>
</dd>
<dt><a href="#getRole">getRole(roleName, [tenantName])</a> ⇒ <code><a href="#Role">Role</a></code></dt>
<dd><p>Gets a role by the specified role name and tenant name.
If tenant name is not specified will use the tenant of the user currently logged in the application, if available.</p>
</dd>
<dt><a href="#getSession">getSession()</a> ⇒ <code><a href="#Session">Session</a></code></dt>
<dd><p>Gets the current user session or null if no session initialized (no user is currently <a href="#login">logged in</a>).</p>
</dd>
<dt><a href="#getSessionCount">getSessionCount()</a> ⇒ <code>Number</code></dt>
<dd><p>Gets the number of all unique sessions which have ever been initialized in the application.
This includes both active sessions (for users currently logged in the application)
and inactive sessions (sessions from the past which have already been closed).</p>
</dd>
<dt><a href="#getTenant">getTenant([name])</a> ⇒ <code><a href="#Tenant">Tenant</a></code></dt>
<dd><p>Gets a tenant by its unique tenant name.
If tenant name is not specified then will return the tenant of the currently logged in user.
If tenant name is not specified and no user is currently logged in then will return null.</p>
</dd>
<dt><a href="#getTenants">getTenants()</a> ⇒ <code><a href="#Tenant">[ &#x27;Array&#x27; ].&lt;Tenant&gt;</a></code></dt>
<dd><p>Gets all tenants in the system.</p>
</dd>
<dt><a href="#getUser">getUser([userName], [tenantName])</a> ⇒ <code><a href="#User">User</a></code></dt>
<dd><p>Gets a user by the specified username and tenant name.
If username is not specified will return the user currently logged in the application, if available.</p>
</dd>
<dt><a href="#getUsers">getUsers()</a> ⇒ <code><a href="#User">[ &#x27;Array&#x27; ].&lt;User&gt;</a></code></dt>
<dd><p>Gets all users in the system.</p>
</dd>
<dt><a href="#getVersion">getVersion()</a> ⇒ <code>String</code></dt>
<dd><p>Gets the version of this module</p>
</dd>
<dt><a href="#login">login(user, [userUid], [permissionsToApply])</a> ⇒ <code>Boolean</code></dt>
<dd><p>Logs in the specified user and initializes a new <a href="#Session">Session</a> for it.
The login request will not be successful if the user account or the parent <a href="#User+getTenant">tenant</a> account <a href="#User+isLocked">is locked</a> and the lock has not <a href="#User+getLockExpiration">expired</a> yet.
The login request will not be successful also if no <a href="#User+getPermissions">permissions</a> have been granted to the specified user.
This method internally calls the standard Servoy security.login().</p>
</dd>
<dt><a href="#logout">logout()</a></dt>
<dd><p>Logs the current user out of the application and closes the associated <a href="#Session">Session</a>.
This method internally calls security.logout() to end the Servoy client session.</p>
</dd>
<dt><a href="#syncPermissions">syncPermissions([forcePermissionRemoval])</a></dt>
<dd><p>Utility to sync permission records to the internal, design-time Servoy Security Groups.
This should be called on solution import or on startup
This action will create new permission records.</p>
<p>NOTE: This action will not delete permissions which have been removed from internal security.
Design-time groups should never be renamed. They will be seen only as an ADD and will lose their tie to roles.</p>
</dd>
</dl>

<a name="Permission"></a>

## Permission
Represents a security permission in the system. Mapped internally to a Servoy security group which must be defined.



* [Permission](#Permission)
    * [.addRole(role)](#Permission+addRole) ⇒ [<code>Permission</code>](#Permission)
    * [.getDisplayName()](#Permission+getDisplayName) ⇒ <code>String</code>
    * [.getName()](#Permission+getName) ⇒ <code>String</code>
    * [.getRoles()](#Permission+getRoles) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Role&gt;</code>](#Role)
    * [.getUsers()](#Permission+getUsers) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User)
    * [.hasRole(role)](#Permission+hasRole) ⇒ <code>Boolean</code>
    * [.removeRole(role)](#Permission+removeRole) ⇒ [<code>Permission</code>](#Permission)
    * [.setDisplayName([displayName])](#Permission+setDisplayName) ⇒ [<code>Permission</code>](#Permission)
    * [new Permission(record)](#new_Permission_new)


* * *

<a name="Permission+addRole"></a>

### permission.addRole(role) ⇒ [<code>Permission</code>](#Permission)
Grants this permission to the specified role.
The permission will be granted to all users that are members of the specified role.
<br/>
If the tenant of this permission is a master tenant, the role will also be added to the same permission for all the slaves of this permission tenant.
<br/>
You cannot grant permission to role of a master tenant when logged in as an user.
You cannot grant permission to role of a slave tenant at anytime.

**Returns**: [<code>Permission</code>](#Permission) - This permission for call-chaining support.
 Throws an exception when permission cannot be granted.  


| Param | Type | Description |
| --- | --- | --- |
| role | [<code>Role</code>](#Role) | The role object to which the permission should be granted. |


* * *

<a name="Permission+getDisplayName"></a>

### permission.getDisplayName() ⇒ <code>String</code>
Gets the display name of this permission.
The display name can be set using [setDisplayName](#Permission+setDisplayName).

**Returns**: <code>String</code> - The display name of the permission. Can be null.  


* * *

<a name="Permission+getName"></a>

### permission.getName() ⇒ <code>String</code>
Gets the name of this permission.
The permission name is unique in the system and matches a Servoy security group name.

**Returns**: <code>String</code> - The name of the permission.  


* * *

<a name="Permission+getRoles"></a>

### permission.getRoles() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Role&gt;</code>](#Role)
Gets all the roles to which this permission is granted.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Role&gt;</code>](#Role) - An array with all roles to which this permission is granted or an empty array if the permission has not been granted to any role.  


* * *

<a name="Permission+getUsers"></a>

### permission.getUsers() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User)
Gets all users whom this permission is granted to via the users' role membership.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User) - An array with all users whom this permission is granted to or an empty array if no user has this permission.  


* * *

<a name="Permission+hasRole"></a>

### permission.hasRole(role) ⇒ <code>Boolean</code>
Checks if this permission is granted to the specified role.

**Returns**: <code>Boolean</code> - True if this permission is granted to the specified role.  


| Param | Type | Description |
| --- | --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | The role object or the name of the role to check. |


* * *

<a name="Permission+removeRole"></a>

### permission.removeRole(role) ⇒ [<code>Permission</code>](#Permission)
Removes this permission from the specified role.
The permission will no longer be granted to all users that are members of the specified role.
<br/>
If the tenant of this permission is a master tenant, the role will also be removed from the same permission for all the slaves of this permission tenant.
<br/>
You cannot remove permission from role of a master tenant when logged in as an user.
You cannot remove permission from role of a slave tenant at anytime.

**Returns**: [<code>Permission</code>](#Permission) - This permission for call-chaining support.
 Throws an exception when permission cannot be removed.  


| Param | Type | Description |
| --- | --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | The role object or the name of the role to remove. |


* * *

<a name="Permission+setDisplayName"></a>

### permission.setDisplayName([displayName]) ⇒ [<code>Permission</code>](#Permission)
Sets the display name of this permission.

**Returns**: [<code>Permission</code>](#Permission) - This permission for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| [displayName] | <code>String</code> | The display name to use. |


* * *

<a name="new_Permission_new"></a>

### new Permission(record)
Permission objects cannot be created through the API.
They are created automatically when the scope is loaded.
Use [getPermission](#getPermission) or [getPermissions](#getPermissions) to get permission objects.
Creating permission objects with the new operator is reserved for internal use only.



| Param | Type |
| --- | --- |
| record | <code>[ &#x27;JSRecord&#x27; ].&lt;permissions&gt;</code> | 


* * *

<a name="Role"></a>

## Role
Security role which can have [user](#User) members and can be granted [permissions](#Permission).



* [Role](#Role)
    * [.addPermission(permission)](#Role+addPermission) ⇒ [<code>Role</code>](#Role)
    * [.addUser(user)](#Role+addUser) ⇒ [<code>Role</code>](#Role)
    * [.getDisplayName()](#Role+getDisplayName) ⇒ <code>String</code>
    * [.getName()](#Role+getName) ⇒ <code>String</code>
    * [.getPermissions()](#Role+getPermissions) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Permission&gt;</code>](#Permission)
    * [.getTenant()](#Role+getTenant) ⇒ [<code>Tenant</code>](#Tenant)
    * [.getUsers()](#Role+getUsers) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User)
    * [.hasPermission(permission)](#Role+hasPermission) ⇒ <code>Boolean</code>
    * [.hasUser(user)](#Role+hasUser) ⇒ <code>Boolean</code>
    * [.removePermission(permission)](#Role+removePermission) ⇒ [<code>Role</code>](#Role)
    * [.removeUser(user)](#Role+removeUser) ⇒ [<code>Role</code>](#Role)
    * [.setDisplayName(displayName)](#Role+setDisplayName) ⇒ [<code>Role</code>](#Role)
    * [new Role(record)](#new_Role_new)


* * *

<a name="Role+addPermission"></a>

### role.addPermission(permission) ⇒ [<code>Role</code>](#Role)
Grants the specified permission to this role.
Any users that are members of this role will be granted the permission.\
<br/>
If the tenant of this role is a master tenant, the permission will also be added to the same role in all slaves of this role tenant.
<br/>
You cannot grant permission to role of a master tenant when logged in as an user.
You cannot grant permission to role of a slave tenant at anytime.

**Returns**: [<code>Role</code>](#Role) - This role for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| permission | [<code>Permission</code>](#Permission) \| <code>String</code> | The permission object or name of permission to add.\  Throws an exception when permission cannot be grant. |


* * *

<a name="Role+addUser"></a>

### role.addUser(user) ⇒ [<code>Role</code>](#Role)
Adds the specified user as member of this role.
All permissions granted to this role will be granted to the user.

**Returns**: [<code>Role</code>](#Role) - This role for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| user | [<code>User</code>](#User) \| <code>String</code> | The user object or username of user to add. The user must be associated with the tenant of this role. |


* * *

<a name="Role+getDisplayName"></a>

### role.getDisplayName() ⇒ <code>String</code>
Gets the display name of this role.

**Returns**: <code>String</code> - The display name of this role. Can be null.  


* * *

<a name="Role+getName"></a>

### role.getName() ⇒ <code>String</code>
Gets the name of this role. The role name is unique to the associated tenant.

**Returns**: <code>String</code> - The role name.  


* * *

<a name="Role+getPermissions"></a>

### role.getPermissions() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Permission&gt;</code>](#Permission)
Gets all the permissions granted to this role.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Permission&gt;</code>](#Permission) - An array with all permissions granted to this role or an empty array if no permissions are granted.  


* * *

<a name="Role+getTenant"></a>

### role.getTenant() ⇒ [<code>Tenant</code>](#Tenant)
Gets the tenant which this role belongs to.

**Returns**: [<code>Tenant</code>](#Tenant) - The tenant which this role belongs to.  


* * *

<a name="Role+getUsers"></a>

### role.getUsers() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User)
Gets all the users who are members of this role.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User) - An array with all users who are members of this role or an empty array if the role has no members.  


* * *

<a name="Role+hasPermission"></a>

### role.hasPermission(permission) ⇒ <code>Boolean</code>
Checks if the specified permission is granted to this role.

**Returns**: <code>Boolean</code> - True if the specified permission is granted to this role.  


| Param | Type | Description |
| --- | --- | --- |
| permission | [<code>Permission</code>](#Permission) \| <code>String</code> | The permission object or name of permission to check. |


* * *

<a name="Role+hasUser"></a>

### role.hasUser(user) ⇒ <code>Boolean</code>
Checks if the specified user is a member of this role.

**Returns**: <code>Boolean</code> - True if the specified user is a member of this role.  


| Param | Type | Description |
| --- | --- | --- |
| user | [<code>User</code>](#User) \| <code>String</code> | The user object or username of user to check. The user must be associated with the tenant of this role. |


* * *

<a name="Role+removePermission"></a>

### role.removePermission(permission) ⇒ [<code>Role</code>](#Role)
Removes the specified permission from this role.
The permission will no longer be granted to all users that are members of this role.
<br/>
If the tenant of this role is a master tenant, the permission will also be removed from the same role in all slaves of this role tenant.
<br/>
You cannot remove permission from role of a master tenant when logged in as an user.
You cannot remove permission from role of a slave tenant at anytime.

**Returns**: [<code>Role</code>](#Role) - This role for call-chaining support.
 Throws an exception when permission cannot be removed.  


| Param | Type | Description |
| --- | --- | --- |
| permission | [<code>Permission</code>](#Permission) \| <code>String</code> | The permission object or name of permission to remove. |


* * *

<a name="Role+removeUser"></a>

### role.removeUser(user) ⇒ [<code>Role</code>](#Role)
Removes the specified user from the members of this role.
All permissions granted to this role will no longer be granted to the user.

**Returns**: [<code>Role</code>](#Role) - This role for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| user | [<code>User</code>](#User) \| <code>String</code> | The user object or username of user to remove. |


* * *

<a name="Role+setDisplayName"></a>

### role.setDisplayName(displayName) ⇒ [<code>Role</code>](#Role)
Sets the display name of this role.
<br/>
If the tenant of this role is a master tenant, the displayName will be set to the same role in all slaves of this role tenant.
<br/>
You cannot set the display name to role of a master tenant when logged in as an user.
You cannot set the display name to role of a slave tenant at anytime.

**Returns**: [<code>Role</code>](#Role) - This role for call-chaining support.
 throws an exception if the displayName cannot be changed  


| Param | Type | Description |
| --- | --- | --- |
| displayName | <code>String</code> | The display name to use. |


* * *

<a name="new_Role_new"></a>

### new Role(record)
Use [createRole](#Tenant+createRole) to create role objects.
Creating role objects with the new operator is reserved for internal use only.



| Param | Type |
| --- | --- |
| record | <code>[ &#x27;JSRecord&#x27; ].&lt;roles&gt;</code> | 


* * *

<a name="Session"></a>

## Session
Security application session created by a [User](#User) which starts when the user [logs in](#login) and ends when the user [logs out](#logout).



* [Session](#Session)
    * [.getDuration()](#Session+getDuration) ⇒ <code>Number</code>
    * [.getEnd()](#Session+getEnd) ⇒ <code>Date</code>
    * [.getID()](#Session+getID) ⇒ <code>String</code>
    * [.getIPAddress()](#Session+getIPAddress) ⇒ <code>String</code>
    * [.getServoyClientID()](#Session+getServoyClientID) ⇒ <code>String</code>
    * [.getSolutionName()](#Session+getSolutionName) ⇒ <code>String</code>
    * [.getStart()](#Session+getStart) ⇒ <code>Date</code>
    * [.getTenant()](#Session+getTenant) ⇒ [<code>Tenant</code>](#Tenant)
    * [.getTenantName()](#Session+getTenantName) ⇒ <code>String</code>
    * [.getUser()](#Session+getUser) ⇒ [<code>User</code>](#User)
    * [.getUserAgentString()](#Session+getUserAgentString) ⇒ <code>String</code>
    * [.getUserName()](#Session+getUserName) ⇒ <code>String</code>
    * [.isAbandoned()](#Session+isAbandoned) ⇒ <code>Boolean</code>
    * [.isActive()](#Session+isActive) ⇒ <code>Boolean</code>
    * [.isTerminated()](#Session+isTerminated) ⇒ <code>Boolean</code>
    * [new Session(record)](#new_Session_new)


* * *

<a name="Session+getDuration"></a>

### session.getDuration() ⇒ <code>Number</code>
Gets the session duration in milliseconds (as updated in the database)

**Returns**: <code>Number</code> - The Servoy Client ID associated with the session.  

**Note**: The session duration is updated on each "client ping" which by default is once per minute  

* * *

<a name="Session+getEnd"></a>

### session.getEnd() ⇒ <code>Date</code>
Gets the end datetime of this session.
Can be null if the session is still active or if the session has not been properly closed.
The session end date/time is set by [logout](#logout).

**Returns**: <code>Date</code> - The end date/time of this session.  


* * *

<a name="Session+getID"></a>

### session.getID() ⇒ <code>String</code>
Gets the internal unique ID of this session.
This matches the Servoy Client ID as seen in the Servoy App Server admin page.

**Returns**: <code>String</code> - The internal unique ID of this session.  


* * *

<a name="Session+getIPAddress"></a>

### session.getIPAddress() ⇒ <code>String</code>
Gets the client IP address of the session.

**Returns**: <code>String</code> - The client IP address of the session.  


* * *

<a name="Session+getServoyClientID"></a>

### session.getServoyClientID() ⇒ <code>String</code>
Gets the Servoy Client ID associated with the session (as shown on the Servoy app server admin page).

**Returns**: <code>String</code> - The Servoy Client ID associated with the session.  

**Note**: Multiple user sessions can have the same Servoy Client ID if the client is not closed between different logins (for NG/Web clients this requires complete closing of the browser and not just a tab).  

* * *

<a name="Session+getSolutionName"></a>

### session.getSolutionName() ⇒ <code>String</code>
Gets the name of the Servoy solution that was accessed by this session



* * *

<a name="Session+getStart"></a>

### session.getStart() ⇒ <code>Date</code>
Gets the start date/time of this session.
The session start date/time is set by [login](#login).

**Returns**: <code>Date</code> - The start date/time of this session.  


* * *

<a name="Session+getTenant"></a>

### session.getTenant() ⇒ [<code>Tenant</code>](#Tenant)
Gets the tenant associated with this session.
Returns null if the tenant has been deleted.
In such cases use [getTenantName](#Session+getTenantName) as it will be preserved even if the tenant account is deleted.



* * *

<a name="Session+getTenantName"></a>

### session.getTenantName() ⇒ <code>String</code>
Gets the name of the tenant associated with this session.
It will be available even if the associated tenant account is deleted.

**Returns**: <code>String</code> - The name of the tenant associated with this session.  


* * *

<a name="Session+getUser"></a>

### session.getUser() ⇒ [<code>User</code>](#User)
Gets the user who created this session.
Returns null if the user account has been deleted.
In such cases use [getUserName](#Session+getUserName) as it will be preserved even if the user account is deleted.

**Returns**: [<code>User</code>](#User) - The user who created this session or null if the user account has been deleted.  


* * *

<a name="Session+getUserAgentString"></a>

### session.getUserAgentString() ⇒ <code>String</code>
Gets the client user agent string of the session.
The user agent string will be null if the session was not browser-based.

**Returns**: <code>String</code> - The client user agent string of this session. Can be null.  


* * *

<a name="Session+getUserName"></a>

### session.getUserName() ⇒ <code>String</code>
The username of the user associated with this session.
It will be available even if the associated user account is deleted.

**Returns**: <code>String</code> - The username of the user who created this session.  


* * *

<a name="Session+isAbandoned"></a>

### session.isAbandoned() ⇒ <code>Boolean</code>
Indicates if this session was abandoned and closed due to inactivity and was not closed by [logout](#logout).

**Returns**: <code>Boolean</code> - True if this session was not terminated/closed normally, but has timed out due to inactivity.  


* * *

<a name="Session+isActive"></a>

### session.isActive() ⇒ <code>Boolean</code>
Indicates if this session is still active.

**Returns**: <code>Boolean</code> - True if the session has not been terminated and has not been inactive for longer than the session inactivity timeout period.  


* * *

<a name="Session+isTerminated"></a>

### session.isTerminated() ⇒ <code>Boolean</code>
Indicates if this session was terminated/closed using [logout](#logout) or closed due to inactivity.

**Returns**: <code>Boolean</code> - True if the session was terminated/closed normally or by timeout from inactivity.  


* * *

<a name="new_Session_new"></a>

### new Session(record)
Session objects cannot be created through the API.
They are created automatically when a user is logged in.
Use [getSession](#getSession) to get the current session or [getActiveSessions](#getActiveSessions) to get all active sessions.
Creating session objects with the new operator is reserved for internal use only.



| Param | Type |
| --- | --- |
| record | <code>[ &#x27;JSRecord&#x27; ].&lt;sessions&gt;</code> | 


* * *

<a name="Tenant"></a>

## Tenant
Tenant account which is used to segregate all data. [Users](#User) and [Roles](#Role) belong to a Tenant.



* [Tenant](#Tenant)
    * [.createRole(name)](#Tenant+createRole) ⇒ [<code>Role</code>](#Role)
    * [.createSlave(name)](#Tenant+createSlave) ⇒ [<code>Tenant</code>](#Tenant)
    * [.createUser(userName, [password])](#Tenant+createUser) ⇒ [<code>User</code>](#User)
    * [.deleteRole(role)](#Tenant+deleteRole) ⇒ [<code>Tenant</code>](#Tenant)
    * [.deleteUser(user)](#Tenant+deleteUser) ⇒ <code>Boolean</code>
    * [.getActiveSessions()](#Tenant+getActiveSessions) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Session&gt;</code>](#Session)
    * [.getDisplayName()](#Tenant+getDisplayName) ⇒ <code>String</code>
    * [.getLockExpiration()](#Tenant+getLockExpiration) ⇒ <code>Date</code>
    * [.getLockReason()](#Tenant+getLockReason) ⇒ <code>String</code>
    * [.getName()](#Tenant+getName) ⇒ <code>String</code>
    * [.getRole(name)](#Tenant+getRole) ⇒ [<code>Role</code>](#Role)
    * [.getRoles()](#Tenant+getRoles) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Role&gt;</code>](#Role)
    * [.getSessionCount()](#Tenant+getSessionCount) ⇒ <code>Number</code>
    * [.getSlaves()](#Tenant+getSlaves) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Tenant&gt;</code>](#Tenant)
    * [.getUser(userName)](#Tenant+getUser) ⇒ [<code>User</code>](#User)
    * [.getUsers()](#Tenant+getUsers) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User)
    * [.isLocked()](#Tenant+isLocked) ⇒ <code>Boolean</code>
    * [.isMasterTenant()](#Tenant+isMasterTenant) ⇒ <code>Boolean</code>
    * [.isSlaveTenant()](#Tenant+isSlaveTenant) ⇒ <code>Boolean</code>
    * [.lock([reason], [duration])](#Tenant+lock) ⇒ [<code>Tenant</code>](#Tenant)
    * [.setDisplayName(displayName)](#Tenant+setDisplayName) ⇒ [<code>Tenant</code>](#Tenant)
    * [.unlock()](#Tenant+unlock) ⇒ [<code>Tenant</code>](#Tenant)
    * [new Tenant(record)](#new_Tenant_new)


* * *

<a name="Tenant+createRole"></a>

### tenant.createRole(name) ⇒ [<code>Role</code>](#Role)
Creates a role associated with this tenant using the specified role name.
<br/>
If this is a Master Tenant the created role will be added to all slaves of this Tenant.
<br/>
Cannot create role for a master tenant when logged in as an user.

**Returns**: [<code>Role</code>](#Role) - The role which was created.
 If the role name is not unique to this tenant.  


| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The name of the role to be created. Must be unique to this tenant. |


* * *

<a name="Tenant+createSlave"></a>

### tenant.createSlave(name) ⇒ [<code>Tenant</code>](#Tenant)
Creates a slave of this tenant with the given name.
Modifications to roles and permissions of this tenant will be propagated to all of its slaves.

<br/>
<b>WARNING</b>: Cannot call this function when logged in as an user.

**Returns**: [<code>Tenant</code>](#Tenant) - slave The slave that has been created  


| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The name of the tenant. Must be unique and no longer than 50 characters.  Throws an exception if this function is called when logged in as an user. |


* * *

<a name="Tenant+createUser"></a>

### tenant.createUser(userName, [password]) ⇒ [<code>User</code>](#User)
Creates a user with the specified user name.

**Returns**: [<code>User</code>](#User) - The user which was created.
 If the user name is not specified or is not unique.  

**Note**: If password is not specified the user account will be created with a blank password.
Use [setPassword](#User+setPassword) to set or change the user password.  

| Param | Type | Description |
| --- | --- | --- |
| userName | <code>String</code> | Must be unique in system. |
| [password] | <code>String</code> | The password to use for the new user. |


* * *

<a name="Tenant+deleteRole"></a>

### tenant.deleteRole(role) ⇒ [<code>Tenant</code>](#Tenant)
Deletes the specified role from this tenant.
All associated permissions and grants to users are removed immediately.
Users with active sessions will be affected, but design-time security (CRUD, UI) will not be affected until next log-in.

<br/>
If this is a Master Tenant the deleted role will be deleted also for all slaves of this Tenant.

<br/>
Cannot delete role of a master tenant when logged in as an user.

**Returns**: [<code>Tenant</code>](#Tenant) - This tenant for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | The role object or name of role to be deleted. The role must be associated with this tenant.  throws an exception if the role cannot be deleted. |


* * *

<a name="Tenant+deleteUser"></a>

### tenant.deleteUser(user) ⇒ <code>Boolean</code>
Immediately and permanently deletes the specified user and all security-related records associated with it.
The user will not be deleted if it has active sessions.

**Returns**: <code>Boolean</code> - True if the user is deleted, otherwise false.  

**Note**: USE WITH CAUTION! There is no undo for this operation.  

| Param | Type | Description |
| --- | --- | --- |
| user | [<code>User</code>](#User) \| <code>String</code> | The user object or the username of the user to be deleted. The specified user must be associated with this tenant. |


* * *

<a name="Tenant+getActiveSessions"></a>

### tenant.getActiveSessions() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Session&gt;</code>](#Session)
Gets the active sessions for users associated with this tenant.
This includes any sessions from any device and any location for users associated with this tenant.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Session&gt;</code>](#Session) - An array with all active sessions for users associated with this tenant or an empty array if the are no active sessions.  

**Note**: Any unterminated sessions are deemed to be active when they have not been idle for more than a set timeout period.  

* * *

<a name="Tenant+getDisplayName"></a>

### tenant.getDisplayName() ⇒ <code>String</code>
Gets the display name of this tenant.
The display name can be set using [setDisplayName](#Tenant+setDisplayName).

**Returns**: <code>String</code> - The display name of this tenant. Can be null if a display name is not set.  


* * *

<a name="Tenant+getLockExpiration"></a>

### tenant.getLockExpiration() ⇒ <code>Date</code>
Gets the expiration date/time of the lock created by [lock](#Tenant+lock).
The lock will remain in place until it expires or it is removed using [unlock](#Tenant+unlock).

**Returns**: <code>Date</code> - The date/time when the lock expires. Can be null. The date/time is using the Servoy application server timezone.  


* * *

<a name="Tenant+getLockReason"></a>

### tenant.getLockReason() ⇒ <code>String</code>
Gets the reason for the account lock created by [lock](#Tenant+lock).

**Returns**: <code>String</code> - The lock reason. Can be null.  


* * *

<a name="Tenant+getName"></a>

### tenant.getName() ⇒ <code>String</code>
Gets the name of this tenant.
Tenant names are unique in the system and are specified when the tenant is created.

**Returns**: <code>String</code> - The name of this tenant.  


* * *

<a name="Tenant+getRole"></a>

### tenant.getRole(name) ⇒ [<code>Role</code>](#Role)
Gets a role by name unique to this tenant.

**Returns**: [<code>Role</code>](#Role) - The matching role, or null if a role with the specified name and associated with this tenant is not found.  


| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The name of the role to get. |


* * *

<a name="Tenant+getRoles"></a>

### tenant.getRoles() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Role&gt;</code>](#Role)
Gets the roles associated with this tenant.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Role&gt;</code>](#Role) - An array with the roles associated with this tenant or an empty array if the tenant has no roles.  


* * *

<a name="Tenant+getSessionCount"></a>

### tenant.getSessionCount() ⇒ <code>Number</code>
Gets the number of all unique sessions which have ever been initialized in the system by users associated with this tenant.
This includes both active sessions (for users currently logged in the application)
and inactive sessions (sessions from the past which have already been terminated).

**Returns**: <code>Number</code> - The number of all sessions (active and inactive) for users associated with this tenant.  


* * *

<a name="Tenant+getSlaves"></a>

### tenant.getSlaves() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Tenant&gt;</code>](#Tenant)
Gets all slaves of this tenant
When recursive is true, all slaves of this tenant's slaves are included
<br/>
<b>WARNING</b>: Cannot call this function when logged in as an user.

 Throws an exception if this function is called when logged in as an user.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Tenant&gt;</code>](#Tenant) - slaves Array of tenants that have this tenant as their master  


* * *

<a name="Tenant+getUser"></a>

### tenant.getUser(userName) ⇒ [<code>User</code>](#User)
Gets the user (associated with this tenant) specified by the username.

**Returns**: [<code>User</code>](#User) - The matching user or null if a user with the specified username and associated with this tenant is not found.  


| Param | Type | Description |
| --- | --- | --- |
| userName | <code>String</code> | The username of the user. |


* * *

<a name="Tenant+getUsers"></a>

### tenant.getUsers() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User)
Gets all users for this tenant.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User) - An array with all users associated with this tenant or an empty array if the tenant has no users.  


* * *

<a name="Tenant+isLocked"></a>

### tenant.isLocked() ⇒ <code>Boolean</code>
Indicates if the tenant account is locked using [lock](#Tenant+lock).

**Returns**: <code>Boolean</code> - True if the tenant account is currently locked and the lock has not expired.  


* * *

<a name="Tenant+isMasterTenant"></a>

### tenant.isMasterTenant() ⇒ <code>Boolean</code>
Returns true if this Tenant is a master (template) tenant
<br/>
<b>WARNING</b>: When the user is already logged, can call this function only for the tenant of the logged user; 
cannot call this function for other tenants when logged in as an user.

**Returns**: <code>Boolean</code> - isMasterTenant Whether this tenant is a master to other tenants

 Throws an exception when logged in as an user and called for another tenant than the tenant of the logged user.  


* * *

<a name="Tenant+isSlaveTenant"></a>

### tenant.isSlaveTenant() ⇒ <code>Boolean</code>
Returns true if this Tenant is a slave tenant

**Returns**: <code>Boolean</code> - isMasterTenant Whether this tenant is a master to other tenants  


* * *

<a name="Tenant+lock"></a>

### tenant.lock([reason], [duration]) ⇒ [<code>Tenant</code>](#Tenant)
Locks the tenant account preventing its users from logging in.
The lock will remain in place until it expires (if a duration was specified) or it is removed using {Tenant#unlock}.
Users with active sessions will be unaffected until subsequent login attempts.
Can be called even if the tenant is already locked. In such cases the lock reason and duration will be reset.

**Returns**: [<code>Tenant</code>](#Tenant) - This tenant for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| [reason] | <code>String</code> | The reason for the lock. |
| [duration] | <code>Number</code> | The duration of the lock (in milliseconds). If no duration specified, the lock will remain until {Tenant#unlock} is called. |


* * *

<a name="Tenant+setDisplayName"></a>

### tenant.setDisplayName(displayName) ⇒ [<code>Tenant</code>](#Tenant)
Sets the display name of this tenant.

**Returns**: [<code>Tenant</code>](#Tenant) - This tenant for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| displayName | <code>String</code> | The display name to use. |


* * *

<a name="Tenant+unlock"></a>

### tenant.unlock() ⇒ [<code>Tenant</code>](#Tenant)
Removes the lock on the tenant account which is created by [lock](#Tenant+lock).
Can be safely called even if the tenant is not locked.

**Returns**: [<code>Tenant</code>](#Tenant) - This tenant for call-chaining support.  


* * *

<a name="new_Tenant_new"></a>

### new Tenant(record)
Use [createTenant](#createTenant) to create tenant objects. Creating tenant objects with the new operator is reserved for internal use only.



| Param | Type | Description |
| --- | --- | --- |
| record | <code>[ &#x27;JSRecord&#x27; ].&lt;tenants&gt;</code> | The database record where the tenant account information is stored. |


* * *

<a name="User"></a>

## User
Application user account associated with a [Tenant](#Tenant). Security [Permissions](#Permission) are granted to users through their [Role](#Role) membership.



* [User](#User)
    * [.addRole(role)](#User+addRole) ⇒ [<code>User</code>](#User)
    * [.checkPassword(password)](#User+checkPassword) ⇒ <code>Boolean</code>
    * [.generateAccessToken([duration])](#User+generateAccessToken) ⇒ <code>String</code>
    * [.getActiveSessions()](#User+getActiveSessions) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Session&gt;</code>](#Session)
    * [.getDisplayName()](#User+getDisplayName) ⇒ <code>String</code>
    * [.getEmail()](#User+getEmail) ⇒ <code>String</code>
    * [.getLockExpiration()](#User+getLockExpiration) ⇒ <code>Date</code>
    * [.getLockReason()](#User+getLockReason) ⇒ <code>String</code>
    * [.getPermissions()](#User+getPermissions) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Permission&gt;</code>](#Permission)
    * [.getRoles()](#User+getRoles) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Role&gt;</code>](#Role)
    * [.getSessionCount()](#User+getSessionCount) ⇒ <code>Number</code>
    * [.getTenant()](#User+getTenant) ⇒ [<code>Tenant</code>](#Tenant)
    * [.getUserName()](#User+getUserName) ⇒ <code>String</code>
    * [.hasPermission(permission)](#User+hasPermission) ⇒ <code>Boolean</code>
    * [.hasRole(role)](#User+hasRole) ⇒ <code>Boolean</code>
    * [.isLocked()](#User+isLocked) ⇒ <code>Boolean</code>
    * [.lock([reason], [duration])](#User+lock) ⇒ [<code>User</code>](#User)
    * [.removeRole(role)](#User+removeRole) ⇒ [<code>User</code>](#User)
    * [.setDisplayName(displayName)](#User+setDisplayName) ⇒ [<code>User</code>](#User)
    * [.setEmail(email)](#User+setEmail) ⇒ [<code>User</code>](#User)
    * [.setPassword(password)](#User+setPassword) ⇒ [<code>User</code>](#User)
    * [.unlock()](#User+unlock) ⇒ [<code>User</code>](#User)
    * [new User(record)](#new_User_new)


* * *

<a name="User+addRole"></a>

### user.addRole(role) ⇒ [<code>User</code>](#User)
Adds this user as member of the specified role and grants the user all permissions which the role has.

**Returns**: [<code>User</code>](#User) - This user for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | The role object or role name to use. The role must be associated with the tenant of this user. |


* * *

<a name="User+checkPassword"></a>

### user.checkPassword(password) ⇒ <code>Boolean</code>
Checks if the specified password matches the password of this user.
User password can be set when the user is created or by using [setPassword](#User+setPassword).

**Returns**: <code>Boolean</code> - True if the specified password matches the password of this user.  


| Param | Type | Description |
| --- | --- | --- |
| password | <code>String</code> | The password (plain-text) to check. |


* * *

<a name="User+generateAccessToken"></a>

### user.generateAccessToken([duration]) ⇒ <code>String</code>
Generates a secure access token to authenticate this user within a window of validity of the specified duration.
The generated access token can be used with [consumeAccessToken](#consumeAccessToken).

**Returns**: <code>String</code> - The generated access token.  


| Param | Type | Description |
| --- | --- | --- |
| [duration] | <code>Number</code> | The duration of token validity in milliseconds. Default is 30 minutes in future. |


* * *

<a name="User+getActiveSessions"></a>

### user.getActiveSessions() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Session&gt;</code>](#Session)
Gets the active sessions this user.
This includes any sessions from any device and any location for this user.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Session&gt;</code>](#Session) - An array with all active sessions for this user or an empty array if the are no active sessions.  

**Note**: Any unterminated sessions are deemed to be active when they have not been idle for more than a set timeout period.  

* * *

<a name="User+getDisplayName"></a>

### user.getDisplayName() ⇒ <code>String</code>
Gets the display name of this user, i.e. "Jane Doe".
The display name can be set using [setDisplayName](#User+setDisplayName).

**Returns**: <code>String</code> - The display name of this user.  


* * *

<a name="User+getEmail"></a>

### user.getEmail() ⇒ <code>String</code>
**Returns**: <code>String</code> - The email of this user.  


* * *

<a name="User+getLockExpiration"></a>

### user.getLockExpiration() ⇒ <code>Date</code>
Gets the expiration date/time of the lock created by [lock](#User+lock).
The lock will remain in place until it expires or it is removed using [unlock](#User+unlock).

**Returns**: <code>Date</code> - The date/time when the lock expires. Can be null. The date/time is using the Servoy application server timezone.  


* * *

<a name="User+getLockReason"></a>

### user.getLockReason() ⇒ <code>String</code>
Gets the reason for the account lock created by [lock](#User+lock).

**Returns**: <code>String</code> - The lock reason. Can be null.  


* * *

<a name="User+getPermissions"></a>

### user.getPermissions() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Permission&gt;</code>](#Permission)
Gets all the permissions granted to this user via its roles membership.
Result will exclude duplicates.
Permissions cannot be granted directly to the user.
Use [addRole](#User+addRole) or [addUser](#Role+addUser) to make the user a member
of specific roles and all role permissions will be granted to the user.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Permission&gt;</code>](#Permission) - An array with the permissions granted to this user or an empty array if the user has no permissions.  


* * *

<a name="User+getRoles"></a>

### user.getRoles() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Role&gt;</code>](#Role)
Gets all the roles that this user is member of.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Role&gt;</code>](#Role) - An array with all roles which this user is member of or an empty array if the user is not a member of any role.  


* * *

<a name="User+getSessionCount"></a>

### user.getSessionCount() ⇒ <code>Number</code>
Gets the number of all unique sessions which have ever been initialized in the system by this user.
This includes both active sessions (for users currently logged in the application)
and inactive sessions (sessions from the past which have already been terminated).

**Returns**: <code>Number</code> - The number of all sessions (active and inactive) for this user.  


* * *

<a name="User+getTenant"></a>

### user.getTenant() ⇒ [<code>Tenant</code>](#Tenant)
Returns the tenant that owns this user account.

**Returns**: [<code>Tenant</code>](#Tenant) - The parent tenant associated with this user.  


* * *

<a name="User+getUserName"></a>

### user.getUserName() ⇒ <code>String</code>
Gets the username of this user which was specified when the user was created.
The username cannot be changed after the user is created and is unique to the associated tenant.

**Returns**: <code>String</code> - The username of this user.  


* * *

<a name="User+hasPermission"></a>

### user.hasPermission(permission) ⇒ <code>Boolean</code>
Checks if the this user is granted the specified permission via the user's role membership.
Permissions cannot be granted directly to the user.
Use [addRole](#User+addRole) or [addUser](#Role+addUser) to make the user a member
of specific roles and all role permissions will be granted to the user.

**Returns**: <code>Boolean</code> - True if the user has been granted the specified permission.  


| Param | Type | Description |
| --- | --- | --- |
| permission | [<code>Permission</code>](#Permission) \| <code>String</code> | The permission object or permission name to check. |


* * *

<a name="User+hasRole"></a>

### user.hasRole(role) ⇒ <code>Boolean</code>
Checks if this user is a member of the specified role.

**Returns**: <code>Boolean</code> - True if the user is a member of the specified role.  


| Param | Type | Description |
| --- | --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | The role object or role name to check. The role must be associated with the tenant of this user. |


* * *

<a name="User+isLocked"></a>

### user.isLocked() ⇒ <code>Boolean</code>
Indicates if the use account is locked using [lock](#User+lock).

**Returns**: <code>Boolean</code> - True if the user account is currently locked and the lock has not expired.  


* * *

<a name="User+lock"></a>

### user.lock([reason], [duration]) ⇒ [<code>User</code>](#User)
Locks the user account preventing it from logging in.
The lock will remain in place until it expires (if a duration was specified) or it is removed using {User#unlock}.
Users with active sessions will be unaffected until subsequent login attempts.
Can be called even if the user account is already locked. In such cases the lock reason and duration will be reset.

**Returns**: [<code>User</code>](#User) - This user for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| [reason] | <code>String</code> | The reason for the lock. |
| [duration] | <code>Number</code> | The duration of the lock (in milliseconds). If no duration specified, the lock will remain until {User#unlock} is called. |


* * *

<a name="User+removeRole"></a>

### user.removeRole(role) ⇒ [<code>User</code>](#User)
Removes the membership of this user from the specified role.
All permissions of the role will no longer be granted to the user.

**Returns**: [<code>User</code>](#User) - This user for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | The role object or role name to use. The role must be associated with the tenant of this user. |


* * *

<a name="User+setDisplayName"></a>

### user.setDisplayName(displayName) ⇒ [<code>User</code>](#User)
Sets the display name of this user.

**Returns**: [<code>User</code>](#User) - This user for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| displayName | <code>String</code> | The display name to use. |


* * *

<a name="User+setEmail"></a>

### user.setEmail(email) ⇒ [<code>User</code>](#User)
**Returns**: [<code>User</code>](#User) - This user for call-chaining support.  


| Param | Type |
| --- | --- |
| email | <code>String</code> | 


* * *

<a name="User+setPassword"></a>

### user.setPassword(password) ⇒ [<code>User</code>](#User)
Sets the users password.
The specified plain-text password will not be stored.
Only its hash will be stored and used for password validation.
The actual plain-text password cannot be retrieved from the stored hash.

**Returns**: [<code>User</code>](#User) - This user for call-chaining support.  


| Param | Type | Description |
| --- | --- | --- |
| password | <code>String</code> | The plain-text password to use. |


* * *

<a name="User+unlock"></a>

### user.unlock() ⇒ [<code>User</code>](#User)
Removes the lock on the user account which is created by [lock](#User+lock).
Can be safely called even if the user account is not locked.

**Returns**: [<code>User</code>](#User) - This user for call-chaining support.  


* * *

<a name="new_User_new"></a>

### new User(record)


| Param | Type |
| --- | --- |
| record | <code>[ &#x27;JSRecord&#x27; ].&lt;users&gt;</code> | 


* * *

<a name="changeExternalDBTransactionSupportFlag"></a>

## changeExternalDBTransactionSupportFlag(mustSupportExternalTransactions)
Use this method to change the behavior of the svySecurity module with respect
to DB transactions.

If the flag is set to false (default) then when saving or deleting security-related records
if an external DB transaction is detected the operation will fail.
If the flag is set to true then when saving or deleting security-related records the
module will start/commit a DB transaction only if an external DB transaction
is not detected. On exceptions any DB transaction will be rolled back
regardless if it is started internally or externally (exceptions will be propagated
to the external transaction so callers will be able to react on them accordingly)


**Note**: If using external DB transactions then callers are responsible for refreshing
the state of security-related objects upon transaction rollbacks which occur after
successful calls to the svySecurity API.  

| Param | Type | Description |
| --- | --- | --- |
| mustSupportExternalTransactions | <code>Boolean</code> | The value for the supportExternalDBTransaction flag to set. |


* * *

<a name="cloneTenant"></a>

## cloneTenant(tenantToClone, name, [makeSlave]) ⇒ [<code>Tenant</code>](#Tenant)
Creates and returns a new tenant with the specified name as a clone of the given tenant.
The names of tenants must be unique in the system.
The cloned tenant has the same roles and role permissions as the original.
When makeSlave is true, the newly created clone will be a slave of the tenant to clone,
inheriting all role / permission changes made to the master.
<br/>
<b>WARNING</b>: Cannot call this function when logged in as an user.

**Returns**: [<code>Tenant</code>](#Tenant) - The cloned tenant that is created.
 Throws an exception if this function is called when logged in as an user.  


| Param | Type | Description |
| --- | --- | --- |
| tenantToClone | [<code>Tenant</code>](#Tenant) | The tenant to clone from |
| name | <code>String</code> | The name of the tenant. Must be unique and no longer than 50 characters. |
| [makeSlave] | <code>Boolean</code> | When true, the cloned tenant will be a slave of the tenant to clone (defaults to false). |


* * *

<a name="consumeAccessToken"></a>

## consumeAccessToken(token) ⇒ [<code>User</code>](#User)
Consumes a secure-access token and returns the user associated with the token if a valid match was found.
Tokens may be used only once to identify a user.
Subsequent calls to consume the same token will fail.
Secure-access tokens are created with [generateAccessToken](#User+generateAccessToken)

**Returns**: [<code>User</code>](#User) - The user associated with the specified token or null if the token is not valid or has expired.  

**Note**: An error will be thrown if this method is called from within an active user session.  

| Param | Type | Description |
| --- | --- | --- |
| token | <code>String</code> | The secure-access token to use. |


* * *

<a name="createTenant"></a>

## createTenant(name) ⇒ [<code>Tenant</code>](#Tenant)
Creates and returns a new tenant with the specified name.
The names of tenants must be unique in the system.

**Returns**: [<code>Tenant</code>](#Tenant) - The tenant that is created.  


| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The name of the tenant. Must be unique and no longer than 50 characters. |


* * *

<a name="deleteTenant"></a>

## deleteTenant(tenant) ⇒ <code>Boolean</code>
Immediately and permanently deletes the specified tenant and all records associated with it, including all users and roles.
Tenant will not be deleted if it has users with active sessions.
<br/>
If the deleted tenant is a Master tenant and is a slave of another master tenant, this operation will replace the master tenant of it's direct slaves with the master of the tenant that is deleted;
If the delated tenant is a Master tenant and has no Master tenant, this operation will remove the master from all it's direct slaves.

**Returns**: <code>Boolean</code> - False if tenant could not be deleted, most commonly because of active user sessions associated with the tenant.  

**Note**: USE WITH CAUTION! There is no undo for this operation.  

| Param | Type | Description |
| --- | --- | --- |
| tenant | [<code>Tenant</code>](#Tenant) \| <code>String</code> | The tenant object or the name of the tenant to delete. |


* * *

<a name="getActiveSessions"></a>

## getActiveSessions() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Session&gt;</code>](#Session)
Gets all active sessions for the application.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Session&gt;</code>](#Session) - An array will all active sessions or an empty array if there are no active sessions.  

**Note**: If users close the application without [logging out](#logout) then their sessions will remain active for a period of time.  

* * *

<a name="getPermission"></a>

## getPermission(name) ⇒ [<code>Permission</code>](#Permission)
Gets a permission by its unique permission name.

**Returns**: [<code>Permission</code>](#Permission) - The specified permission or null if a permission with the specified name is not found.  


| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The name of the permission. |


* * *

<a name="getPermissions"></a>

## getPermissions() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Permission&gt;</code>](#Permission)
Gets all permissions available in this application.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Permission&gt;</code>](#Permission) - An array with all permissions or an empty array if no permissions are defined.  


* * *

<a name="getRole"></a>

## getRole(roleName, [tenantName]) ⇒ [<code>Role</code>](#Role)
Gets a role by the specified role name and tenant name.
If tenant name is not specified will use the tenant of the user currently logged in the application, if available.

**Returns**: [<code>Role</code>](#Role) - The specified role or null if not found.  

**Note**: Will fail if tenant is not specified and user is not logged in and multiple roles are found with the specified role name but associated with different tenants.  

| Param | Type | Description |
| --- | --- | --- |
| roleName | <code>String</code> | The name of the role to get. |
| [tenantName] | <code>String</code> | If not specified will use the tenant of the current logged in user (if user is not currently logged in |


* * *

<a name="getSession"></a>

## getSession() ⇒ [<code>Session</code>](#Session)
Gets the current user session or null if no session initialized (no user is currently [logged in](#login)).

**Returns**: [<code>Session</code>](#Session) - The current session or null if a user is not currently logged in.  

**Note**: Sessions represent authenticated user sessions. They are not initialized until after user login.  

* * *

<a name="getSessionCount"></a>

## getSessionCount() ⇒ <code>Number</code>
Gets the number of all unique sessions which have ever been initialized in the application.
This includes both active sessions (for users currently logged in the application)
and inactive sessions (sessions from the past which have already been closed).

**Returns**: <code>Number</code> - The number of all sessions (active and closed).  


* * *

<a name="getTenant"></a>

## getTenant([name]) ⇒ [<code>Tenant</code>](#Tenant)
Gets a tenant by its unique tenant name.
If tenant name is not specified then will return the tenant of the currently logged in user.
If tenant name is not specified and no user is currently logged in then will return null.

**Returns**: [<code>Tenant</code>](#Tenant) - The tenant or null if not found / no user is logged in.  


| Param | Type | Description |
| --- | --- | --- |
| [name] | <code>String</code> | The name of the tenant to get. Or null to get the current tenant. |

**Example**  
```js
//get the tenant of the current user
var currentUserTenant = scopes.svySecurity.getTenant();
//get a specific tenant
var tenant = scopes.svySecurity.getTenant('tenantNameToGet');
```

* * *

<a name="getTenants"></a>

## getTenants() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Tenant&gt;</code>](#Tenant)
Gets all tenants in the system.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;Tenant&gt;</code>](#Tenant) - An array with all tenants or an empty array if no tenants are defined.  


* * *

<a name="getUser"></a>

## getUser([userName], [tenantName]) ⇒ [<code>User</code>](#User)
Gets a user by the specified username and tenant name.
If username is not specified will return the user currently logged in the application, if available.

**Returns**: [<code>User</code>](#User) - The specified user (or current user if parameters are not specified) or null if the specified user does not exist (or if parameters are not specified and a user is not logged in currently).  

**Note**: Will fail if tenant is not specified and user is not logged in and multiple users are found with the specified username but associated with different tenants.  

| Param | Type | Description |
| --- | --- | --- |
| [userName] | <code>String</code> | The username of the user to return. Can be null to get the current user. |
| [tenantName] | <code>String</code> | The name of the tenant associated with the user. Can be null if username is also null when getting the current user. |


* * *

<a name="getUsers"></a>

## getUsers() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User)
Gets all users in the system.

**Returns**: [<code>[ &#x27;Array&#x27; ].&lt;User&gt;</code>](#User) - An array with all users or an empty array if no users are defined.  


* * *

<a name="getVersion"></a>

## getVersion() ⇒ <code>String</code>
Gets the version of this module

**Returns**: <code>String</code> - the version of the module using the format Major.Minor.Revision  


* * *

<a name="login"></a>

## login(user, [userUid], [permissionsToApply]) ⇒ <code>Boolean</code>
Logs in the specified user and initializes a new [Session](#Session) for it.
The login request will not be successful if the user account or the parent [tenant](#User+getTenant) account [is locked](#User+isLocked) and the lock has not [expired](#User+getLockExpiration) yet.
The login request will not be successful also if no [permissions](#User+getPermissions) have been granted to the specified user.
This method internally calls the standard Servoy security.login().

**Returns**: <code>Boolean</code> - Returns true if the login was successful and a user [Session](#Session) was created, otherwise false.  

**Note**: This method does not perform any password checks - for validation of user passwords use [User.checkPassword](#User+checkPassword).  

| Param | Type | Description |
| --- | --- | --- |
| user | [<code>User</code>](#User) | The user to log in. |
| [userUid] | <code>String</code> \| <code>UUID</code> | The uid to log the user in with (defaults to userName) |
| [permissionsToApply] | <code>[ &#x27;Array&#x27; ].&lt;(String\|Permission)&gt;</code> | Optional permissions to assign to the user. Note that these permissions cannot be asked for using User.getPermissions() or User.hasPermission(). |


* * *

<a name="logout"></a>

## logout()
Logs the current user out of the application and closes the associated [Session](#Session).
This method internally calls security.logout() to end the Servoy client session.



* * *

<a name="syncPermissions"></a>

## syncPermissions([forcePermissionRemoval])
Utility to sync permission records to the internal, design-time Servoy Security Groups.
This should be called on solution import or on startup
This action will create new permission records.

NOTE: This action will not delete permissions which have been removed from internal security.
Design-time groups should never be renamed. They will be seen only as an ADD and will lose their tie to roles.



| Param | Type | Description |
| --- | --- | --- |
| [forcePermissionRemoval] | <code>Boolean</code> | if true then permissions without a matching Servoy security group will be deleted regardless if they have been granted to any role or not; if false (default) then permissions without a matching Servoy security group will be deleted only if they have not been granted to any role |


* * *

