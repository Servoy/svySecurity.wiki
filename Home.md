## Members

<dl>
<dt><a href="#sessionID">sessionID</a> : <code>String</code></dt>
<dd></dd>
<dt><a href="#activeTenantName">activeTenantName</a> : <code>String</code></dt>
<dd></dd>
<dt><a href="#activeUserName">activeUserName</a> : <code>String</code></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#login">login(user)</a> ⇒ <code>Boolean</code></dt>
<dd></dd>
<dt><a href="#logout">logout()</a></dt>
<dd><p>Logs the current user out of the application</p>
</dd>
<dt><a href="#createTenant">createTenant(name)</a> ⇒ <code><a href="#new_Tenant_new">Tenant</a></code></dt>
<dd><p>Creates and returns new tenant with the specified name.
Tenants names must be unique in the system.</p>
</dd>
<dt><a href="#getTenants">getTenants()</a> ⇒ <code><a href="#new_Tenant_new">Array.&lt;Tenant&gt;</a></code></dt>
<dd><p>Get all the tenants in the system</p>
</dd>
<dt><a href="#getTenant">getTenant([name])</a> ⇒ <code><a href="#new_Tenant_new">Tenant</a></code></dt>
<dd><p>Gets the specified tenant. If no tenant name is specified, the current tenant is returned</p>
</dd>
<dt><a href="#deleteTenant">deleteTenant(tenant)</a> ⇒ <code>Boolean</code></dt>
<dd><p>Immediately and permanently deletes the specified tenant and all supporting records, including all users and roles
Tenant will not be deleted if it has users w/ active sessions
NOTE: USE WITH CAUTION! There is no undo.</p>
</dd>
<dt><a href="#getUser">getUser([userName], [tenantName])</a> ⇒ <code><a href="#new_User_new">User</a></code></dt>
<dd><p>Gets the user by specified username, or null to get the current logged-in user</p>
</dd>
<dt><a href="#getUsers">getUsers()</a> ⇒ <code><a href="#new_User_new">Array.&lt;User&gt;</a></code></dt>
<dd></dd>
<dt><a href="#getPermissions">getPermissions()</a> ⇒ <code><a href="#new_Permission_new">Array.&lt;Permission&gt;</a></code></dt>
<dd><p>Gets all of the permissions in this application</p>
</dd>
<dt><a href="#getPermission">getPermission(name)</a> ⇒ <code><a href="#new_Permission_new">Permission</a></code></dt>
<dd><p>Gets a permission by unique display name</p>
</dd>
<dt><a href="#getSession">getSession()</a> ⇒ <code><a href="#new_Session_new">Session</a></code></dt>
<dd><p>Gets the current session, null if no session initialized
NOTE: Sessions represent authenticated user sessions
They are not initialized until after login.</p>
</dd>
<dt><a href="#getActiveSessions">getActiveSessions()</a> ⇒ <code><a href="#new_Session_new">Array.&lt;Session&gt;</a></code></dt>
<dd><p>Gets all the active sessions for this system.</p>
</dd>
<dt><a href="#getSessionCount">getSessionCount()</a> ⇒ <code>Number</code></dt>
<dd><p>Gets the number of unique logins this system has from any location at any time</p>
</dd>
<dt><a href="#consumeAccessToken">consumeAccessToken(token)</a> ⇒ <code><a href="#new_User_new">User</a></code></dt>
<dd><p>Consumes a secure-access token and returns a user if a valid match was found
Tokens may be used only once to identify a user. Subsequent calls to consume the same token will fail.</p>
</dd>
</dl>

<a name="sessionID"></a>

## sessionID : <code>String</code>
**Kind**: global variable  
**Access**: protected  
<a name="activeTenantName"></a>

## activeTenantName : <code>String</code>
**Kind**: global variable  
**Access**: protected  
<a name="activeUserName"></a>

## activeUserName : <code>String</code>
**Kind**: global variable  
**Access**: protected  
<a name="login"></a>

## login(user) ⇒ <code>Boolean</code>
**Kind**: global function  
**Access**: public  

| Param | Type |
| --- | --- |
| user | [<code>User</code>](#new_User_new) | 

<a name="logout"></a>

## logout()
Logs the current user out of the application

**Kind**: global function  
**Access**: public  
<a name="createTenant"></a>

## createTenant(name) ⇒ [<code>Tenant</code>](#new_Tenant_new)
Creates and returns new tenant with the specified name.
Tenants names must be unique in the system.

**Kind**: global function  
**Returns**: [<code>Tenant</code>](#new_Tenant_new) - The tenant that is created  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The name of the tenant. Must be unique. |

<a name="getTenants"></a>

## getTenants() ⇒ [<code>Array.&lt;Tenant&gt;</code>](#new_Tenant_new)
Get all the tenants in the system

**Kind**: global function  
**Access**: public  
<a name="getTenant"></a>

## getTenant([name]) ⇒ [<code>Tenant</code>](#new_Tenant_new)
Gets the specified tenant. If no tenant name is specified, the current tenant is returned

**Kind**: global function  
**Returns**: [<code>Tenant</code>](#new_Tenant_new) - The tenant or null if not found / no logged-in user  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| [name] | <code>String</code> | The name of the tenant to get. Or null to get the current tenant. |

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
| tenant | [<code>Tenant</code>](#new_Tenant_new) \| <code>String</code> | The tenant object or name of tenant |

<a name="deleteTenant..tenantName"></a>

### deleteTenant~tenantName : <code>String</code>
**Kind**: inner property of [<code>deleteTenant</code>](#deleteTenant)  
<a name="getUser"></a>

## getUser([userName], [tenantName]) ⇒ [<code>User</code>](#new_User_new)
Gets the user by specified username, or null to get the current logged-in user

**Kind**: global function  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| [userName] | <code>String</code> | The username, can be null to get the current user |
| [tenantName] | <code>String</code> | The name of the tenant, can be null if username is also null when getting the current user |

<a name="getUsers"></a>

## getUsers() ⇒ [<code>Array.&lt;User&gt;</code>](#new_User_new)
**Kind**: global function  
**Access**: public  
<a name="getPermissions"></a>

## getPermissions() ⇒ [<code>Array.&lt;Permission&gt;</code>](#new_Permission_new)
Gets all of the permissions in this application

**Kind**: global function  
**Access**: public  
<a name="getPermission"></a>

## getPermission(name) ⇒ [<code>Permission</code>](#new_Permission_new)
Gets a permission by unique display name

**Kind**: global function  
**Returns**: [<code>Permission</code>](#new_Permission_new) - The permission or null if not found  
**Access**: public  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The display name of the permission |

<a name="getSession"></a>

## getSession() ⇒ [<code>Session</code>](#new_Session_new)
Gets the current session, null if no session initialized
NOTE: Sessions represent authenticated user sessions
They are not initialized until after login.

**Kind**: global function  
**Access**: public  
**See**: login();  
<a name="getActiveSessions"></a>

## getActiveSessions() ⇒ [<code>Array.&lt;Session&gt;</code>](#new_Session_new)
Gets all the active sessions for this system.

**Kind**: global function  
**Access**: public  
<a name="getSessionCount"></a>

## getSessionCount() ⇒ <code>Number</code>
Gets the number of unique logins this system has from any location at any time

**Kind**: global function  
**Access**: public  
<a name="consumeAccessToken"></a>

## consumeAccessToken(token) ⇒ [<code>User</code>](#new_User_new)
Consumes a secure-access token and returns a user if a valid match was found
Tokens may be used only once to identify a user. Subsequent calls to consume the same token will fail.

**Kind**: global function  
**Returns**: [<code>User</code>](#new_User_new) - The matching user or null if the token is not valid.
TODO what to do if called when security tables are already filtered for another tenant ?  
**Access**: public  

| Param | Type |
| --- | --- |
| token | <code>String</code> | 

