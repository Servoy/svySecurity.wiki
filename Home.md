## Classes

<table>
  <thead>
    <tr>
      <th>Global</th><th>Description</th>
    </tr>
  </thead>
  <tbody>
<tr>
    <td><a href="#Permission">Permission</a></td>
    <td><p>Represents a security permission in the system. Mapped internally to a Servoy security group which must be defined.</p>
</td>
    </tr>
<tr>
    <td><a href="#Role">Role</a></td>
    <td></td>
    </tr>
<tr>
    <td><a href="#Session">Session</a></td>
    <td></td>
    </tr>
<tr>
    <td><a href="#Tenant">Tenant</a></td>
    <td></td>
    </tr>
<tr>
    <td><a href="#User">User</a></td>
    <td></td>
    </tr>
</tbody>
</table>

## Members

<table>
  <thead>
    <tr>
      <th>Global</th><th>Description</th>
    </tr>
  </thead>
  <tbody>
<tr>
    <td><a href="#activeTenantName">activeTenantName</a> : <code>String</code></td>
    <td><p>Stores the tenant name of the current user. Used internally for relation filters.</p>
</td>
    </tr>
<tr>
    <td><a href="#activeUserName">activeUserName</a> : <code>String</code></td>
    <td><p>Stores the username of the current user. Used internally for relation filters.</p>
</td>
    </tr>
<tr>
    <td><a href="#sessionID">sessionID</a> : <code>String</code></td>
    <td><p>Stores the session ID of the current user. Used internally for relation filters.</p>
</td>
    </tr>
</tbody>
</table>

## Functions

<table>
  <thead>
    <tr>
      <th>Global</th><th>Description</th>
    </tr>
  </thead>
  <tbody>
<tr>
    <td><a href="#consumeAccessToken">consumeAccessToken(token)</a> ⇒ <code><a href="#User">User</a></code></td>
    <td><p>Consumes a secure-access token and returns a user if a valid match was found
Tokens may be used only once to identify a user. Subsequent calls to consume the same token will fail.</p>
</td>
    </tr>
<tr>
    <td><a href="#createTenant">createTenant(name)</a> ⇒ <code><a href="#Tenant">Tenant</a></code></td>
    <td><p>Creates and returns new tenant with the specified name.
Tenants names must be unique in the system.</p>
</td>
    </tr>
<tr>
    <td><a href="#deleteTenant">deleteTenant(tenant)</a> ⇒ <code>Boolean</code></td>
    <td><p>Immediately and permanently deletes the specified tenant and all supporting records, including all users and roles
Tenant will not be deleted if it has users w/ active sessions
NOTE: USE WITH CAUTION! There is no undo.</p>
</td>
    </tr>
<tr>
    <td><a href="#getActiveSessions">getActiveSessions()</a> ⇒ <code><a href="#Session">Array.&lt;Session&gt;</a></code></td>
    <td><p>Gets all the active sessions for this system.</p>
</td>
    </tr>
<tr>
    <td><a href="#getPermission">getPermission(name)</a> ⇒ <code><a href="#Permission">Permission</a></code></td>
    <td><p>Gets a permission by unique display name</p>
</td>
    </tr>
<tr>
    <td><a href="#getPermissions">getPermissions()</a> ⇒ <code><a href="#Permission">Array.&lt;Permission&gt;</a></code></td>
    <td><p>Gets all of the permissions in this application</p>
</td>
    </tr>
<tr>
    <td><a href="#getSession">getSession()</a> ⇒ <code><a href="#Session">Session</a></code></td>
    <td><p>Gets the current session, null if no session initialized
NOTE: Sessions represent authenticated user sessions
They are not initialized until after login.</p>
</td>
    </tr>
<tr>
    <td><a href="#getSessionCount">getSessionCount()</a> ⇒ <code>Number</code></td>
    <td><p>Gets the number of unique logins this system has from any location at any time</p>
</td>
    </tr>
<tr>
    <td><a href="#getTenant">getTenant([name])</a> ⇒ <code><a href="#Tenant">Tenant</a></code></td>
    <td><p>Gets the specified tenant. If no tenant name is specified, the current tenant is returned</p>
</td>
    </tr>
<tr>
    <td><a href="#getTenants">getTenants()</a> ⇒ <code><a href="#Tenant">Array.&lt;Tenant&gt;</a></code></td>
    <td><p>Get all the tenants in the system</p>
</td>
    </tr>
<tr>
    <td><a href="#getUser">getUser([userName], [tenantName])</a> ⇒ <code><a href="#User">User</a></code></td>
    <td><p>Gets the user by specified username, or null to get the current logged-in user</p>
</td>
    </tr>
<tr>
    <td><a href="#getUsers">getUsers()</a> ⇒ <code><a href="#User">Array.&lt;User&gt;</a></code></td>
    <td></td>
    </tr>
<tr>
    <td><a href="#login">login(user)</a> ⇒ <code>Boolean</code></td>
    <td><p>Logs in the specified user and initializes a new session for it.
The login request will not be successful if the user account or the parent tenant account is locked 
and the lock has not expired yet. The login request will not be successful also 
if no permissions have been granted to the specified user. 
This method internally calls the standard Servoy security.login. 
Note: This method does not perform any password checks - for validating user password use: User.checkPassword(password).</p>
</td>
    </tr>
<tr>
    <td><a href="#logout">logout()</a></td>
    <td><p>Logs the current user out of the application and closes the active session.</p>
</td>
    </tr>
</tbody>
</table>

<a name="Permission"></a>

## Permission
Represents a security permission in the system. Mapped internally to a Servoy security group which must be defined.

**Kind**: global class  
**Access**: protected  

* [Permission](#Permission)
    * [.addRole(role)](#Permission+addRole) ⇒ [<code>Permission</code>](#Permission)
    * [.getDisplayName()](#Permission+getDisplayName) ⇒ <code>String</code>
    * [.getName()](#Permission+getName) ⇒ <code>String</code>
    * [.getRoles()](#Permission+getRoles) ⇒ [<code>Array.&lt;Role&gt;</code>](#Role)
    * [.getUsers()](#Permission+getUsers) ⇒ [<code>Array.&lt;User&gt;</code>](#User)
    * [.hasRole(role)](#Permission+hasRole) ⇒ <code>Boolean</code>
    * [.removeRole(role)](#Permission+removeRole) ⇒ [<code>Permission</code>](#Permission)
    * [.setDisplayName([displayName])](#Permission+setDisplayName) ⇒ [<code>Permission</code>](#Permission)
    * [new Permission(record)](#new_Permission_new)


* * *

<a name="Permission+addRole"></a>

### permission.addRole(role) ⇒ [<code>Permission</code>](#Permission)
Grants this permission to a new role

**Kind**: instance method of [<code>Permission</code>](#Permission)  
**Returns**: [<code>Permission</code>](#Permission) - Returns this permission for call-chaining  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| role | [<code>Role</code>](#Role) | The role to add |


* * *

<a name="Permission+getDisplayName"></a>

### permission.getDisplayName() ⇒ <code>String</code>
**Kind**: instance method of [<code>Permission</code>](#Permission)  
**Access**: public  

* * *

<a name="Permission+getName"></a>

### permission.getName() ⇒ <code>String</code>
Gets the display name of this permission

**Kind**: instance method of [<code>Permission</code>](#Permission)  
**Access**: public  

* * *

<a name="Permission+getRoles"></a>

### permission.getRoles() ⇒ [<code>Array.&lt;Role&gt;</code>](#Role)
Gets all the roles to which this permission is granted

**Kind**: instance method of [<code>Permission</code>](#Permission)  
**Access**: public  

* * *

<a name="Permission+getUsers"></a>

### permission.getUsers() ⇒ [<code>Array.&lt;User&gt;</code>](#User)
**Kind**: instance method of [<code>Permission</code>](#Permission)  
**Access**: public  

* * *

<a name="Permission+hasRole"></a>

### permission.hasRole(role) ⇒ <code>Boolean</code>
Checks if this permission has the specified role

**Kind**: instance method of [<code>Permission</code>](#Permission)  
**Access**: public  

| Param | Type |
| --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | 


* * *

<a name="Permission+removeRole"></a>

### permission.removeRole(role) ⇒ [<code>Permission</code>](#Permission)
Removes this granted permission from the specified role

**Kind**: instance method of [<code>Permission</code>](#Permission)  
**Returns**: [<code>Permission</code>](#Permission) - Returns this permission for call-chaining  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | The role to remove |


* * *

<a name="Permission+setDisplayName"></a>

### permission.setDisplayName([displayName]) ⇒ [<code>Permission</code>](#Permission)
**Kind**: instance method of [<code>Permission</code>](#Permission)  
**Access**: public  

| Param | Type |
| --- | --- |
| [displayName] | <code>String</code> | 


* * *

<a name="new_Permission_new"></a>

### new Permission(record)

| Param | Type |
| --- | --- |
| record | <code>JSRecord.&lt;svy_security.permissions&gt;</code> | 


* * *

<a name="Role"></a>

## Role
**Kind**: global class  
**Access**: protected  

* [Role](#Role)
    * [.addPermission(permission)](#Role+addPermission) ⇒ [<code>Role</code>](#Role)
        * [~permissionName](#Role+addPermission..permissionName) : <code>String</code>
    * [.addUser(user)](#Role+addUser) ⇒ [<code>Role</code>](#Role)
        * [~userName](#Role+addUser..userName) : <code>String</code>
    * [.getDisplayName()](#Role+getDisplayName) ⇒ <code>String</code>
    * [.getName()](#Role+getName) ⇒ <code>String</code>
    * [.getPermissions()](#Role+getPermissions) ⇒ [<code>Array.&lt;Permission&gt;</code>](#Permission)
    * [.getTenant()](#Role+getTenant) ⇒ [<code>Tenant</code>](#Tenant)
    * [.getUsers()](#Role+getUsers) ⇒ [<code>Array.&lt;User&gt;</code>](#User)
    * [.hasPermission(permission)](#Role+hasPermission) ⇒ <code>Boolean</code>
    * [.hasUser(user)](#Role+hasUser) ⇒ <code>Boolean</code>
    * [.removePermission(permission)](#Role+removePermission) ⇒ [<code>Role</code>](#Role)
    * [.removeUser(user)](#Role+removeUser) ⇒ [<code>Role</code>](#Role)
    * [.setDisplayName(displayName)](#Role+setDisplayName) ⇒ [<code>Role</code>](#Role)
    * [.setName(name)](#Role+setName) ⇒ [<code>Role</code>](#Role)
    * [new Role(record)](#new_Role_new)


* * *

<a name="Role+addPermission"></a>

### role.addPermission(permission) ⇒ [<code>Role</code>](#Role)
Grants the specified permission to this role. 
Any users with this role with inherit the permission

**Kind**: instance method of [<code>Role</code>](#Role)  
**Returns**: [<code>Role</code>](#Role) - this role for call-chaining  
**Access**: public  

| Param | Type |
| --- | --- |
| permission | [<code>Permission</code>](#Permission) \| <code>String</code> | 


* * *

<a name="Role+addPermission..permissionName"></a>

#### addPermission~permissionName : <code>String</code>
**Kind**: inner property of [<code>addPermission</code>](#Role+addPermission)  

* * *

<a name="Role+addUser"></a>

### role.addUser(user) ⇒ [<code>Role</code>](#Role)
Grants this role to the specified user

**Kind**: instance method of [<code>Role</code>](#Role)  
**Returns**: [<code>Role</code>](#Role) - this role for call-chaining  
**Access**: public  

| Param | Type |
| --- | --- |
| user | [<code>User</code>](#User) | 


* * *

<a name="Role+addUser..userName"></a>

#### addUser~userName : <code>String</code>
**Kind**: inner property of [<code>addUser</code>](#Role+addUser)  

* * *

<a name="Role+getDisplayName"></a>

### role.getDisplayName() ⇒ <code>String</code>
**Kind**: instance method of [<code>Role</code>](#Role)  
**Access**: public  

* * *

<a name="Role+getName"></a>

### role.getName() ⇒ <code>String</code>
Gets the unique display name of this role

**Kind**: instance method of [<code>Role</code>](#Role)  
**Access**: public  

* * *

<a name="Role+getPermissions"></a>

### role.getPermissions() ⇒ [<code>Array.&lt;Permission&gt;</code>](#Permission)
Gets all the permissions granted to this role

**Kind**: instance method of [<code>Role</code>](#Role)  
**Access**: public  

* * *

<a name="Role+getTenant"></a>

### role.getTenant() ⇒ [<code>Tenant</code>](#Tenant)
Gets the tenant owning this role

**Kind**: instance method of [<code>Role</code>](#Role)  
**Access**: public  

* * *

<a name="Role+getUsers"></a>

### role.getUsers() ⇒ [<code>Array.&lt;User&gt;</code>](#User)
Gets all the users to which this role is granted

**Kind**: instance method of [<code>Role</code>](#Role)  
**Access**: public  

* * *

<a name="Role+hasPermission"></a>

### role.hasPermission(permission) ⇒ <code>Boolean</code>
Checks if this role is granted the specified permission

**Kind**: instance method of [<code>Role</code>](#Role)  
**Access**: public  

| Param | Type |
| --- | --- |
| permission | [<code>Permission</code>](#Permission) \| <code>String</code> | 


* * *

<a name="Role+hasUser"></a>

### role.hasUser(user) ⇒ <code>Boolean</code>
Checks if this role is granted to the specified user

**Kind**: instance method of [<code>Role</code>](#Role)  
**Access**: public  

| Param | Type |
| --- | --- |
| user | [<code>User</code>](#User) \| <code>String</code> | 


* * *

<a name="Role+removePermission"></a>

### role.removePermission(permission) ⇒ [<code>Role</code>](#Role)
Removes the specified permission from this role

**Kind**: instance method of [<code>Role</code>](#Role)  
**Returns**: [<code>Role</code>](#Role) - this role for call-chaining  
**Access**: public  

| Param | Type |
| --- | --- |
| permission | [<code>Permission</code>](#Permission) \| <code>String</code> | 


* * *

<a name="Role+removeUser"></a>

### role.removeUser(user) ⇒ [<code>Role</code>](#Role)
Removes this granted role from the specified user

**Kind**: instance method of [<code>Role</code>](#Role)  
**Returns**: [<code>Role</code>](#Role) - this role for call-chaining  
**Access**: public  

| Param | Type |
| --- | --- |
| user | [<code>User</code>](#User) \| <code>String</code> | 


* * *

<a name="Role+setDisplayName"></a>

### role.setDisplayName(displayName) ⇒ [<code>Role</code>](#Role)
**Kind**: instance method of [<code>Role</code>](#Role)  
**Access**: public  

| Param | Type |
| --- | --- |
| displayName | <code>String</code> | 


* * *

<a name="Role+setName"></a>

### role.setName(name) ⇒ [<code>Role</code>](#Role)
Sets the display name of this role, must be unique in tenant

**Kind**: instance method of [<code>Role</code>](#Role)  
**Returns**: [<code>Role</code>](#Role) - this role for call-chaining  
**Access**: public  

| Param | Type |
| --- | --- |
| name | <code>String</code> | 


* * *

<a name="new_Role_new"></a>

### new Role(record)

| Param | Type |
| --- | --- |
| record | <code>JSRecord.&lt;svy_security.roles&gt;</code> | 


* * *

<a name="Session"></a>

## Session
**Kind**: global class  
**Access**: protected  

* [Session](#Session)
    * [.getEnd()](#Session+getEnd) ⇒ <code>Date</code>
    * [.getID()](#Session+getID) ⇒ <code>String</code>
    * [.getIPAddress()](#Session+getIPAddress) ⇒ <code>String</code>
    * [.getLastActivity()](#Session+getLastActivity) ⇒ <code>Date</code>
    * [.getStart()](#Session+getStart) ⇒ <code>Date</code>
    * [.getTenant()](#Session+getTenant) ⇒ [<code>Tenant</code>](#Tenant)
    * [.getTenantName()](#Session+getTenantName) ⇒ <code>String</code>
    * [.getUser()](#Session+getUser) ⇒ [<code>User</code>](#User)
    * [.getUserAgentString()](#Session+getUserAgentString) ⇒ <code>String</code>
    * [.getUserName()](#Session+getUserName) ⇒ <code>String</code>
    * [.isAbandoned()](#Session+isAbandoned) ⇒ <code>Boolean</code>
    * [.isActive()](#Session+isActive) ⇒ <code>Boolean</code>
    * [.isTerminated()](#Session+isTerminated) ⇒ <code>Boolean</code>
    * [.sendPing()](#Session+sendPing)
    * [new Session(record)](#new_Session_new)


* * *

<a name="Session+getEnd"></a>

### session.getEnd() ⇒ <code>Date</code>
Gets the end datetime of this session, null if the session is still active, or not properly terminated.
NOTE: If a session is not properly terminated, one can compare the last clien ping property to the start to determine if the session is abandoned

**Kind**: instance method of [<code>Session</code>](#Session)  
**Access**: public  

* * *

<a name="Session+getID"></a>

### session.getID() ⇒ <code>String</code>
Gets the internal ID of this session

**Kind**: instance method of [<code>Session</code>](#Session)  
**Access**: public  

* * *

<a name="Session+getIPAddress"></a>

### session.getIPAddress() ⇒ <code>String</code>
Gets the client IP address of the session

**Kind**: instance method of [<code>Session</code>](#Session)  
**Access**: public  

* * *

<a name="Session+getLastActivity"></a>

### session.getLastActivity() ⇒ <code>Date</code>
Gets the most recent time of known session activity.
NOTE: If a session is not properly terminated, one can compare the last client ping property to the start to determine if the session is abandoned

**Kind**: instance method of [<code>Session</code>](#Session)  
**Access**: public  

* * *

<a name="Session+getStart"></a>

### session.getStart() ⇒ <code>Date</code>
Gets the start datetime for this session

**Kind**: instance method of [<code>Session</code>](#Session)  
**Access**: public  

* * *

<a name="Session+getTenant"></a>

### session.getTenant() ⇒ [<code>Tenant</code>](#Tenant)
Gets the tenant for this session
Returns null if the tenant has been deleted. Instead use getTenantName

**Kind**: instance method of [<code>Session</code>](#Session)  
**Access**: public  

* * *

<a name="Session+getTenantName"></a>

### session.getTenantName() ⇒ <code>String</code>
**Kind**: instance method of [<code>Session</code>](#Session)  
**Returns**: <code>String</code> - The tenant name at the time of login  
**Access**: public  

* * *

<a name="Session+getUser"></a>

### session.getUser() ⇒ [<code>User</code>](#User)
Gets the user of this session
Returns null if the user has been deleted. Instead use getUserName

**Kind**: instance method of [<code>Session</code>](#Session)  
**Access**: public  
**See**: Session.getUserName  

* * *

<a name="Session+getUserAgentString"></a>

### session.getUserAgentString() ⇒ <code>String</code>
Gets the user agent string of the client session.
The string will be null if the session was not browser-based

**Kind**: instance method of [<code>Session</code>](#Session)  
**Access**: public  

* * *

<a name="Session+getUserName"></a>

### session.getUserName() ⇒ <code>String</code>
**Kind**: instance method of [<code>Session</code>](#Session)  
**Returns**: <code>String</code> - The user name at the time of login  
**Access**: public  

* * *

<a name="Session+isAbandoned"></a>

### session.isAbandoned() ⇒ <code>Boolean</code>
Indicates if this session was abandoned

**Kind**: instance method of [<code>Session</code>](#Session)  
**Returns**: <code>Boolean</code> - True if this session was not terminated normally, but has timed out  
**Access**: public  

* * *

<a name="Session+isActive"></a>

### session.isActive() ⇒ <code>Boolean</code>
Indicates if this sesssion is still active

**Kind**: instance method of [<code>Session</code>](#Session)  
**Returns**: <code>Boolean</code> - True if the session has not terminated and has not been inactive for longer than the timeout period  
**Access**: public  

* * *

<a name="Session+isTerminated"></a>

### session.isTerminated() ⇒ <code>Boolean</code>
Indicates if this session was terminated

**Kind**: instance method of [<code>Session</code>](#Session)  
**Returns**: <code>Boolean</code> - True when session was terminated normally or by timeout from inactivity  
**Access**: public  

* * *

<a name="Session+sendPing"></a>

### session.sendPing()
Records a client ping in the database. Internal user only.
NOTE: This should only be called within this scope.

**Kind**: instance method of [<code>Session</code>](#Session)  
**Access**: protected  

* * *

<a name="new_Session_new"></a>

### new Session(record)
TODO Tie to servoy session JSClient ID and refactor isXXX methods ?


| Param | Type |
| --- | --- |
| record | <code>JSRecord.&lt;svy_security.sessions&gt;</code> | 


* * *

<a name="Tenant"></a>

## Tenant
**Kind**: global class  
**Access**: protected  

* [Tenant](#Tenant)
    * [.createRole(name)](#Tenant+createRole) ⇒ [<code>Role</code>](#Role)
    * [.createUser(userName, [password])](#Tenant+createUser) ⇒ [<code>User</code>](#User)
    * [.deleteRole(role)](#Tenant+deleteRole) ⇒ [<code>Tenant</code>](#Tenant)
    * [.deleteUser(user)](#Tenant+deleteUser) ⇒ <code>Boolean</code>
    * [.getActiveSessions()](#Tenant+getActiveSessions) ⇒ [<code>Array.&lt;Session&gt;</code>](#Session)
    * [.getDisplayName()](#Tenant+getDisplayName) ⇒ <code>String</code>
    * [.getLockExpiration()](#Tenant+getLockExpiration) ⇒ <code>Date</code>
    * [.getLockReason()](#Tenant+getLockReason) ⇒ <code>String</code>
    * [.getName()](#Tenant+getName) ⇒ <code>String</code>
    * [.getRole(name)](#Tenant+getRole) ⇒ [<code>Role</code>](#Role)
    * [.getRoles()](#Tenant+getRoles) ⇒ [<code>Array.&lt;Role&gt;</code>](#Role)
    * [.getSessionCount()](#Tenant+getSessionCount) ⇒ <code>Number</code>
    * [.getUser(userName)](#Tenant+getUser) ⇒ [<code>User</code>](#User)
    * [.getUsers()](#Tenant+getUsers) ⇒ [<code>Array.&lt;User&gt;</code>](#User)
    * [.isLocked()](#Tenant+isLocked) ⇒ <code>Boolean</code>
    * [.lock([reason], [duration])](#Tenant+lock) ⇒ [<code>Tenant</code>](#Tenant)
    * [.setDisplayName(displayName)](#Tenant+setDisplayName) ⇒ [<code>Tenant</code>](#Tenant)
    * [.unlock()](#Tenant+unlock) ⇒ [<code>Tenant</code>](#Tenant)
    * [new Tenant(record)](#new_Tenant_new)


* * *

<a name="Tenant+createRole"></a>

### tenant.createRole(name) ⇒ [<code>Role</code>](#Role)
Creates a role in this tenant with the specified name

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Throws**:

- <code>String</code> If the role name is not unique

**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The name of the role. Must be unique in tenant |


* * *

<a name="Tenant+createUser"></a>

### tenant.createUser(userName, [password]) ⇒ [<code>User</code>](#User)
Creates a user with the specified user name

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Throws**:

- <code>String</code> If the user name is not unique

**Access**: public  
**See**: User.setPassword  

| Param | Type | Description |
| --- | --- | --- |
| userName | <code>String</code> | Must be unique in system |
| [password] | <code>String</code> | Create user with password |


* * *

<a name="Tenant+deleteRole"></a>

### tenant.deleteRole(role) ⇒ [<code>Tenant</code>](#Tenant)
Deletes the role from this tenant. All associated permissions and grants to users are removed immediately.
Users with active sessions will be affected, but design-time security (CRUD, UI) will not be affected until next log-in.

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

| Param | Type |
| --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | 


* * *

<a name="Tenant+deleteUser"></a>

### tenant.deleteUser(user) ⇒ <code>Boolean</code>
NOTE: USE WITH CAUTION! There is no undo.
Immediately and permanently deletes the specified user and all supporting records
User will not be deleted if it has active sessions

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

| Param | Type |
| --- | --- |
| user | [<code>User</code>](#User) \| <code>String</code> | 


* * *

<a name="Tenant+getActiveSessions"></a>

### tenant.getActiveSessions() ⇒ [<code>Array.&lt;Session&gt;</code>](#Session)
Gets the active sessions for this tenant 
This includes any sessions from any device or location
NOTE: Any unterminated sessions are deemed to be active when they not been idle for more than a set timeout period

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="Tenant+getDisplayName"></a>

### tenant.getDisplayName() ⇒ <code>String</code>
**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="Tenant+getLockExpiration"></a>

### tenant.getLockExpiration() ⇒ <code>Date</code>
Indicates the expiration time of the lock
Lock will remain in place until it expires or it is removed using unlock()

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="Tenant+getLockReason"></a>

### tenant.getLockReason() ⇒ <code>String</code>
Indicates the reason for the lock.

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="Tenant+getName"></a>

### tenant.getName() ⇒ <code>String</code>
Gets the name of this tenant which is unique in system

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="Tenant+getRole"></a>

### tenant.getRole(name) ⇒ [<code>Role</code>](#Role)
Gets a role by name unique to this tenant

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Returns**: [<code>Role</code>](#Role) - The matching role, or null if not found  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | the role name |


* * *

<a name="Tenant+getRoles"></a>

### tenant.getRoles() ⇒ [<code>Array.&lt;Role&gt;</code>](#Role)
Gets the roles for this tenant

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="Tenant+getSessionCount"></a>

### tenant.getSessionCount() ⇒ <code>Number</code>
Gets the number of unique logins this tenant has from any location at any time

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="Tenant+getUser"></a>

### tenant.getUser(userName) ⇒ [<code>User</code>](#User)
Gets the named user in this tenant

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Returns**: [<code>User</code>](#User) - The matching user or null of not found  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| userName | <code>String</code> | The unique name of the user |


* * *

<a name="Tenant+getUsers"></a>

### tenant.getUsers() ⇒ [<code>Array.&lt;User&gt;</code>](#User)
Gets all the users for this tenant

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="Tenant+isLocked"></a>

### tenant.isLocked() ⇒ <code>Boolean</code>
Indicates if a tenant account is locked

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="Tenant+lock"></a>

### tenant.lock([reason], [duration]) ⇒ [<code>Tenant</code>](#Tenant)
Locks the tenant account preventing its users from logging in
Lock will remain in place until it expires or it is removed using unlock()
Users with active sessions will be unaffected until subsequent login attempts

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  
**See**: unlock  

| Param | Type | Description |
| --- | --- | --- |
| [reason] | <code>String</code> | The reason for the lock |
| [duration] | <code>Number</code> | The duration of the lock. If no duration specified, the lock will remain until unlock() is called |


* * *

<a name="Tenant+setDisplayName"></a>

### tenant.setDisplayName(displayName) ⇒ [<code>Tenant</code>](#Tenant)
**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

| Param | Type |
| --- | --- |
| displayName | <code>String</code> | 


* * *

<a name="Tenant+unlock"></a>

### tenant.unlock() ⇒ [<code>Tenant</code>](#Tenant)
Removes any lock on the tenant account

**Kind**: instance method of [<code>Tenant</code>](#Tenant)  
**Access**: public  

* * *

<a name="new_Tenant_new"></a>

### new Tenant(record)
Represents a tenant defined in the system. 
 
NOTE: Use the global [createTenant](#createTenant) method to create new tenants. The protected constructor is used only internally.


| Param | Type |
| --- | --- |
| record | <code>JSRecord.&lt;svy_security.tenants&gt;</code> | 


* * *

<a name="User"></a>

## User
**Kind**: global class  
**Access**: protected  

* [User](#User)
    * [.addRole(role)](#User+addRole) ⇒ [<code>User</code>](#User)
    * [.checkPassword(password)](#User+checkPassword) ⇒ <code>Boolean</code>
    * [.generateAccessToken([duration])](#User+generateAccessToken) ⇒ <code>String</code>
    * [.getActiveSessions()](#User+getActiveSessions) ⇒ [<code>Array.&lt;Session&gt;</code>](#Session)
    * [.getDisplayName()](#User+getDisplayName) ⇒ <code>String</code>
    * [.getLockExpiration()](#User+getLockExpiration) ⇒ <code>Date</code>
    * [.getLockReason()](#User+getLockReason) ⇒ <code>String</code>
    * [.getPermissions()](#User+getPermissions) ⇒ [<code>Array.&lt;Permission&gt;</code>](#Permission)
    * [.getRoles()](#User+getRoles) ⇒ [<code>Array.&lt;Role&gt;</code>](#Role)
    * [.getSessionCount()](#User+getSessionCount) ⇒ <code>Number</code>
    * [.getTenant()](#User+getTenant) ⇒ [<code>Tenant</code>](#Tenant)
    * [.getUserName()](#User+getUserName) ⇒ <code>String</code>
    * [.hasPermission(permission)](#User+hasPermission) ⇒ <code>Boolean</code>
    * [.hasRole(role)](#User+hasRole) ⇒ <code>Boolean</code>
    * [.isLocked()](#User+isLocked) ⇒ <code>Boolean</code>
    * [.lock([reason], [duration])](#User+lock) ⇒ [<code>User</code>](#User)
    * [.removeRole(role)](#User+removeRole) ⇒ [<code>User</code>](#User)
    * [.setDisplayName(displayName)](#User+setDisplayName) ⇒ [<code>User</code>](#User)
    * [.setPassword(password)](#User+setPassword) ⇒ [<code>User</code>](#User)
    * [.unlock()](#User+unlock) ⇒ [<code>User</code>](#User)
    * [new User(record)](#new_User_new)


* * *

<a name="User+addRole"></a>

### user.addRole(role) ⇒ [<code>User</code>](#User)
Grants the specified role to this user

**Kind**: instance method of [<code>User</code>](#User)  
**Returns**: [<code>User</code>](#User) - This user for call-chaining  
**Access**: public  

| Param | Type |
| --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | 


* * *

<a name="User+checkPassword"></a>

### user.checkPassword(password) ⇒ <code>Boolean</code>
Checks if the specified password matches this user's hashed password

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

| Param | Type |
| --- | --- |
| password | <code>String</code> | 


* * *

<a name="User+generateAccessToken"></a>

### user.generateAccessToken([duration]) ⇒ <code>String</code>
Generates a secure access token to authenticate this user within a window of validity

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| [duration] | <code>Number</code> | The duration of validity in milliseconds. Default is 30 minutes in future |


* * *

<a name="User+getActiveSessions"></a>

### user.getActiveSessions() ⇒ [<code>Array.&lt;Session&gt;</code>](#Session)
Gets the active sessions for this user 
This includes any sessions from any device or location
NOTE: Any unterminated sessions are deemed to be active when they not been idle for more than a set timeout period

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

* * *

<a name="User+getDisplayName"></a>

### user.getDisplayName() ⇒ <code>String</code>
Gets the display name for this user, i.e. "Jane Doe"

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

* * *

<a name="User+getLockExpiration"></a>

### user.getLockExpiration() ⇒ <code>Date</code>
Indicates when the lock will expire. 
If no expiration is specified, locks will persist until unlock() is called.

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

* * *

<a name="User+getLockReason"></a>

### user.getLockReason() ⇒ <code>String</code>
Indicates the reason indicated for lock.

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  
**See**: User.lock  

* * *

<a name="User+getPermissions"></a>

### user.getPermissions() ⇒ [<code>Array.&lt;Permission&gt;</code>](#Permission)
Gets all the permissions granted to this user via all of their roles
Result will exclude duplicates

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

* * *

<a name="User+getRoles"></a>

### user.getRoles() ⇒ [<code>Array.&lt;Role&gt;</code>](#Role)
Gets all the roles that are granted to this user

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

* * *

<a name="User+getSessionCount"></a>

### user.getSessionCount() ⇒ <code>Number</code>
Gets the number of unique logins this user has from any location at any time

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

* * *

<a name="User+getTenant"></a>

### user.getTenant() ⇒ [<code>Tenant</code>](#Tenant)
Returns the tenant that owns this user

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

* * *

<a name="User+getUserName"></a>

### user.getUserName() ⇒ <code>String</code>
Gets this username

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

* * *

<a name="User+hasPermission"></a>

### user.hasPermission(permission) ⇒ <code>Boolean</code>
Checks if the this user is granted the specified permission via their roles

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

| Param | Type |
| --- | --- |
| permission | [<code>Permission</code>](#Permission) \| <code>String</code> | 


* * *

<a name="User+hasRole"></a>

### user.hasRole(role) ⇒ <code>Boolean</code>
Checks if this user is granted the specified role

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  

| Param | Type |
| --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | 


* * *

<a name="User+isLocked"></a>

### user.isLocked() ⇒ <code>Boolean</code>
Indicates if this user's account is locked

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  
**See**: User.lock  

* * *

<a name="User+lock"></a>

### user.lock([reason], [duration]) ⇒ [<code>User</code>](#User)
Locks the user account preventing them from logging in
Lock will remain in place until it expires or it is removed using unlock()
Users with active sessions will be unaffected until subsequent login attempts

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  
**See**: User.unlock  

| Param | Type | Description |
| --- | --- | --- |
| [reason] | <code>String</code> | The reason. Can be a system code, i18n message or plain text |
| [duration] | <code>Number</code> | The duration of the lock in milliseconds. If no duration supplied, locks will persist until unlock() is called. |


* * *

<a name="User+removeRole"></a>

### user.removeRole(role) ⇒ [<code>User</code>](#User)
Removes the specified role from this user

**Kind**: instance method of [<code>User</code>](#User)  
**Returns**: [<code>User</code>](#User) - This user for call-chaining  
**Access**: public  

| Param | Type |
| --- | --- |
| role | [<code>Role</code>](#Role) \| <code>String</code> | 


* * *

<a name="User+setDisplayName"></a>

### user.setDisplayName(displayName) ⇒ [<code>User</code>](#User)
Sets the display name of this user

**Kind**: instance method of [<code>User</code>](#User)  
**Returns**: [<code>User</code>](#User) - This user for call-chaining  
**Access**: public  

| Param | Type |
| --- | --- |
| displayName | <code>String</code> | 


* * *

<a name="User+setPassword"></a>

### user.setPassword(password) ⇒ [<code>User</code>](#User)
Sets the users password. 
Specified plain-text password will be hashed and cannot be returned.

**Kind**: instance method of [<code>User</code>](#User)  
**Returns**: [<code>User</code>](#User) - This user for call-chaining  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| password | <code>String</code> | The plain-text password. |


* * *

<a name="User+unlock"></a>

### user.unlock() ⇒ [<code>User</code>](#User)
Removes any lock on the user account

**Kind**: instance method of [<code>User</code>](#User)  
**Access**: public  
**See**: User.lock  

* * *

<a name="new_User_new"></a>

### new User(record)

| Param | Type |
| --- | --- |
| record | <code>JSRecord.&lt;svy_security.users&gt;</code> | 


* * *

<a name="consumeAccessToken"></a>

## consumeAccessToken(token) ⇒ [<code>User</code>](#User)
Consumes a secure-access token and returns a user if a valid match was found
Tokens may be used only once to identify a user. Subsequent calls to consume the same token will fail.

**Kind**: global function  
**Returns**: [<code>User</code>](#User) - The matching user or null if the token is not valid.
TODO what to do if called when security tables are already filtered for another tenant ?  
**Access**: public  

| Param | Type |
| --- | --- |
| token | <code>String</code> | 


* * *

<a name="createTenant"></a>

## createTenant(name) ⇒ [<code>Tenant</code>](#Tenant)
Creates and returns new tenant with the specified name.
Tenants names must be unique in the system.

**Kind**: global function  
**Returns**: [<code>Tenant</code>](#Tenant) - The tenant that is created  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The name of the tenant. Must be unique. |


* * *

<a name="deleteTenant"></a>

## deleteTenant(tenant) ⇒ <code>Boolean</code>
Immediately and permanently deletes the specified tenant and all supporting records, including all users and roles
Tenant will not be deleted if it has users w/ active sessions
NOTE: USE WITH CAUTION! There is no undo.

**Kind**: global function  
**Returns**: <code>Boolean</code> - False if tenant was unable to be deleted, most commonly because of active sessions.  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| tenant | [<code>Tenant</code>](#Tenant) \| <code>String</code> | The tenant object or name of tenant |


* * *

<a name="deleteTenant..tenantName"></a>

### deleteTenant~tenantName : <code>String</code>
**Kind**: inner property of [<code>deleteTenant</code>](#deleteTenant)  

* * *

<a name="getActiveSessions"></a>

## getActiveSessions() ⇒ [<code>Array.&lt;Session&gt;</code>](#Session)
Gets all the active sessions for this system.

**Kind**: global function  
**Access**: public  

* * *

<a name="getPermission"></a>

## getPermission(name) ⇒ [<code>Permission</code>](#Permission)
Gets a permission by unique display name

**Kind**: global function  
**Returns**: [<code>Permission</code>](#Permission) - The permission or null if not found  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The display name of the permission |


* * *

<a name="getPermissions"></a>

## getPermissions() ⇒ [<code>Array.&lt;Permission&gt;</code>](#Permission)
Gets all of the permissions in this application

**Kind**: global function  
**Access**: public  

* * *

<a name="getSession"></a>

## getSession() ⇒ [<code>Session</code>](#Session)
Gets the current session, null if no session initialized
NOTE: Sessions represent authenticated user sessions
They are not initialized until after login.

**Kind**: global function  
**Access**: public  
**See**: login();  

* * *

<a name="getSessionCount"></a>

## getSessionCount() ⇒ <code>Number</code>
Gets the number of unique logins this system has from any location at any time

**Kind**: global function  
**Access**: public  

* * *

<a name="getTenant"></a>

## getTenant([name]) ⇒ [<code>Tenant</code>](#Tenant)
Gets the specified tenant. If no tenant name is specified, the current tenant is returned

**Kind**: global function  
**Returns**: [<code>Tenant</code>](#Tenant) - The tenant or null if not found / no logged-in user  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| [name] | <code>String</code> | The name of the tenant to get. Or null to get the current tenant. |


* * *

<a name="getTenants"></a>

## getTenants() ⇒ [<code>Array.&lt;Tenant&gt;</code>](#Tenant)
Get all the tenants in the system

**Kind**: global function  
**Access**: public  

* * *

<a name="getUser"></a>

## getUser([userName], [tenantName]) ⇒ [<code>User</code>](#User)
Gets the user by specified username, or null to get the current logged-in user

**Kind**: global function  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| [userName] | <code>String</code> | The username, can be null to get the current user |
| [tenantName] | <code>String</code> | The name of the tenant, can be null if username is also null when getting the current user |


* * *

<a name="getUsers"></a>

## getUsers() ⇒ [<code>Array.&lt;User&gt;</code>](#User)
**Kind**: global function  
**Access**: public  

* * *

<a name="login"></a>

## login(user) ⇒ <code>Boolean</code>
Logs in the specified user and initializes a new session for it.
The login request will not be successful if the user account or the parent tenant account is locked 
and the lock has not expired yet. The login request will not be successful also 
if no permissions have been granted to the specified user. 
This method internally calls the standard Servoy security.login. 
Note: This method does not perform any password checks - for validating user password use: User.checkPassword(password).

**Kind**: global function  
**Returns**: <code>Boolean</code> - Returns true if the login was successful, otherwise false.  
**Access**: public  

| Param | Type |
| --- | --- |
| user | [<code>User</code>](#User) | 


* * *

<a name="logout"></a>

## logout()
Logs the current user out of the application and closes the active session.

**Kind**: global function  
**Access**: public  

* * *

<a name="activeTenantName"></a>

## activeTenantName : <code>String</code>
Stores the tenant name of the current user. Used internally for relation filters.

**Kind**: global variable  
**Access**: protected  

* * *

<a name="activeUserName"></a>

## activeUserName : <code>String</code>
Stores the username of the current user. Used internally for relation filters.

**Kind**: global variable  
**Access**: protected  

* * *

<a name="sessionID"></a>

## sessionID : <code>String</code>
Stores the session ID of the current user. Used internally for relation filters.

**Kind**: global variable  
**Access**: protected  

* * *

