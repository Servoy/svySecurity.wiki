## Classes

<dl>
<dt><a href="#Property">Property</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#changeExternalDBTransactionSupportFlag">changeExternalDBTransactionSupportFlag(mustSupportExternalTransactions)</a></dt>
<dd><p>Use this method to change the behavior of the svyProperties module with respect
to DB transactions.</p>
<p>If the flag is set to false (default) then when saving or deleting security-related records
if an external DB transaction is detected the operation will fail.
If the flag is set to true then when saving or deleting security-related records the
module will start/commit a DB transaction only if an external DB transaction
is not detected. On exceptions any DB transaction will be rolled back
regardless if it is started internally or externally (exceptions will be propagated
to the external transaction so callers will be able to react on them accordingly)</p>
</dd>
<dt><a href="#deleteProperty">deleteProperty(property)</a> ⇒ <code>Boolean</code></dt>
<dd><p>Immediately and permanently deletes the specified property.</p>
</dd>
<dt><a href="#getGlobalProperty">getGlobalProperty(propertyKey, propertyType)</a> ⇒ <code><a href="#Property">Property</a></code></dt>
<dd><p>Returns the global property with the given key and type<br>
Global properties are properties where the tenant and user name is not set</p>
</dd>
<dt><a href="#getGlobalPropertyValue">getGlobalPropertyValue(propertyKey, propertyType)</a> ⇒ <code>String</code></dt>
<dd><p>Returns the value of the global property with the given key and type<br>
Global properties are properties where the tenant and user name is not set</p>
</dd>
<dt><a href="#getProperties">getProperties(propertyKey, [propertyType], [tenantName], [userName])</a> ⇒ <code><a href="#Property">[ &#x27;Array&#x27; ].&lt;Property&gt;</a></code></dt>
<dd><p>Returns all properties with the given key and type, optional tenant and user name<br></p>
<p>If tenantName is not provided, it will not be queried; if a null value is provided, only global properties are returned<br>
If userName is not provided, it will not be queried; if a null value is provided, only tenant wide properties are returned<br></p>
</dd>
<dt><a href="#getPropertiesByType">getPropertiesByType(propertyType, [tenantName], [userName])</a> ⇒ <code><a href="#Property">[ &#x27;Array&#x27; ].&lt;Property&gt;</a></code></dt>
<dd><p>Returns all properties of the given type, optional tenant and user name<br></p>
<p>If tenantName is not provided, it will not be queried; if a null value is provided, only global properties are returned<br>
If userName is not provided, it will not be queried; if a null value is provided, only tenant wide properties are returned<br></p>
</dd>
<dt><a href="#getProperty">getProperty(propertyKey, propertyType, [tenantName], [userName])</a> ⇒ <code><a href="#Property">Property</a></code></dt>
<dd><p>Returns the property with the given key and type or null if not found<br>
All parameters given need to match exactly</p>
</dd>
<dt><a href="#getTenantProperty">getTenantProperty(propertyKey, propertyType)</a> ⇒ <code><a href="#Property">Property</a></code></dt>
<dd><p>Returns the tenant wide property with the given key and type for the tenant set via <code>setUserName()</code><br>
Tenant wide properties are properties where the user name is not set</p>
</dd>
<dt><a href="#getTenantPropertyValue">getTenantPropertyValue(propertyKey, propertyType)</a> ⇒ <code>String</code></dt>
<dd><p>Returns the value of the tenant wide property with the given key and type for the tenant set via <code>setUserName()</code><br>
Tenant wide properties are properties where the user name is not set</p>
</dd>
<dt><a href="#getUserProperty">getUserProperty(propertyKey, propertyType)</a> ⇒ <code><a href="#Property">Property</a></code></dt>
<dd><p>Returns the property with the given key and type for the user set via <code>setUserName()</code></p>
</dd>
<dt><a href="#getUserPropertyValue">getUserPropertyValue(propertyKey, propertyType)</a> ⇒ <code>String</code></dt>
<dd><p>Returns the value of the property with the given key and type for the user set via <code>setUserName()</code></p>
</dd>
<dt><a href="#getVersion">getVersion()</a> ⇒ <code>String</code></dt>
<dd><p>Gets the version of this module</p>
</dd>
<dt><a href="#setGlobalProperty">setGlobalProperty(propertyKey, propertyType, value)</a> ⇒ <code><a href="#Property">Property</a></code></dt>
<dd><p>Sets the given value to the global property with the given key and type or creates a new property if not found<br>
Global properties are properties where the tenant and user name is not set</p>
</dd>
<dt><a href="#setProperty">setProperty(propertyKey, propertyType, value, userName, tenantName)</a> ⇒ <code><a href="#Property">Property</a></code></dt>
<dd><p>Sets the given value to the property with the given key and type or creates a new property if not found</p>
</dd>
<dt><a href="#setTenantProperty">setTenantProperty(propertyKey, propertyType, value)</a> ⇒ <code><a href="#Property">Property</a></code></dt>
<dd><p>Sets the given value to the tenant wide property with the given key and type or creates a new property if not found<br>
Tenant wide properties are properties where the user name is not set</p>
</dd>
<dt><a href="#setUserName">setUserName(userName, [tenantName])</a></dt>
<dd><p>Sets the user and tenant name for the logged in user<br>
Both are used in all convenience methods to get or set properties for the user or the tenant<br>
When svySecurity is used, this is called automatically after login</p>
</dd>
<dt><a href="#setUserProperty">setUserProperty(propertyKey, propertyType, value)</a> ⇒ <code><a href="#Property">Property</a></code></dt>
<dd><p>Sets the given value to the user property with the given key and type or creates a new property if not found</p>
</dd>
</dl>

<a name="Property"></a>

## Property


* [Property](#Property)
    * [.deleteProperty()](#Property+deleteProperty) ⇒ <code>Boolean</code>
    * [.getDisplayName()](#Property+getDisplayName) ⇒ <code>String</code>
    * [.getPropertyUUID()](#Property+getPropertyUUID) ⇒ <code>UUID</code>
    * [.getPropertyValue()](#Property+getPropertyValue) ⇒ <code>String</code>
    * [.getTenantName()](#Property+getTenantName) ⇒ <code>String</code>
    * [.getUserName()](#Property+getUserName) ⇒ <code>String</code>
    * [.setDisplayName()](#Property+setDisplayName) ⇒ [<code>Property</code>](#Property)
    * [.setPropertyValue(propertyValue)](#Property+setPropertyValue) ⇒ [<code>Property</code>](#Property)
    * [.record](#Property+record) : <code>[ &#x27;JSRecord&#x27; ].&lt;svy\_properties&gt;</code>
    * [new Property(record)](#new_Property_new)


* * *

<a name="Property+deleteProperty"></a>

### property.deleteProperty() ⇒ <code>Boolean</code>
Immediately and permanently deletes this property.

**Returns**: <code>Boolean</code> - true if property could be deleted  

**Note**: USE WITH CAUTION! There is no undo for this operation.  

* * *

<a name="Property+getDisplayName"></a>

### property.getDisplayName() ⇒ <code>String</code>
Gets the display name for this property.

**Returns**: <code>String</code> - The property value of this property. Can be null if a display name is not set.  


* * *

<a name="Property+getPropertyUUID"></a>

### property.getPropertyUUID() ⇒ <code>UUID</code>
Gets the property uuid for this property.

**Returns**: <code>UUID</code> - The property uuid of this property.  


* * *

<a name="Property+getPropertyValue"></a>

### property.getPropertyValue() ⇒ <code>String</code>
Gets the property value for this property.

**Returns**: <code>String</code> - The property value of this property. Can be null if a property value is not set.  


* * *

<a name="Property+getTenantName"></a>

### property.getTenantName() ⇒ <code>String</code>
Gets the tenant name for this property.

**Returns**: <code>String</code> - The property value of this property. Can be null if a display name is not set.  


* * *

<a name="Property+getUserName"></a>

### property.getUserName() ⇒ <code>String</code>
Gets the user name for this property.

**Returns**: <code>String</code> - The property value of this property. Can be null if a display name is not set.  


* * *

<a name="Property+setDisplayName"></a>

### property.setDisplayName() ⇒ [<code>Property</code>](#Property)
Sets the property display name for this property.

**Returns**: [<code>Property</code>](#Property) - The property uuid of this property.  


* * *

<a name="Property+setPropertyValue"></a>

### property.setPropertyValue(propertyValue) ⇒ [<code>Property</code>](#Property)
Sets the property value for this property.

**Returns**: [<code>Property</code>](#Property) - This property for call-chaining support.  


| Param | Type |
| --- | --- |
| propertyValue | <code>String</code> | 


* * *

<a name="Property+record"></a>

### property.record : <code>[ &#x27;JSRecord&#x27; ].&lt;svy\_properties&gt;</code>


* * *

<a name="new_Property_new"></a>

### new Property(record)


| Param | Type |
| --- | --- |
| record | <code>[ &#x27;JSRecord&#x27; ].&lt;svy\_properties&gt;</code> | 


* * *

<a name="changeExternalDBTransactionSupportFlag"></a>

## changeExternalDBTransactionSupportFlag(mustSupportExternalTransactions)
Use this method to change the behavior of the svyProperties module with respect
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
successful calls to the svyProperties API.  

| Param | Type | Description |
| --- | --- | --- |
| mustSupportExternalTransactions | <code>Boolean</code> | The value for the supportExternalDBTransaction flag to set. |


* * *

<a name="deleteProperty"></a>

## deleteProperty(property) ⇒ <code>Boolean</code>
Immediately and permanently deletes the specified property.

**Returns**: <code>Boolean</code> - False if property could not be deleted.  

**Note**: USE WITH CAUTION! There is no undo for this operation.  

| Param | Type | Description |
| --- | --- | --- |
| property | [<code>Property</code>](#Property) \| <code>UUID</code> \| <code>String</code> | The property object or the UUID (UUID or UUID as String) of the property to delete. |


* [deleteProperty(property)](#deleteProperty) ⇒ <code>Boolean</code>
    * [~prop](#deleteProperty..prop) : [<code>Property</code>](#Property)
    * [~propertyString](#deleteProperty..propertyString) : <code>String</code>
    * [~propertyUUID](#deleteProperty..propertyUUID) : <code>UUID</code>


* * *

<a name="deleteProperty..prop"></a>

### deleteProperty~prop : [<code>Property</code>](#Property)


* * *

<a name="deleteProperty..propertyString"></a>

### deleteProperty~propertyString : <code>String</code>


* * *

<a name="deleteProperty..propertyUUID"></a>

### deleteProperty~propertyUUID : <code>UUID</code>


* * *

<a name="getGlobalProperty"></a>

## getGlobalProperty(propertyKey, propertyType) ⇒ [<code>Property</code>](#Property)
Returns the global property with the given key and type<br>
Global properties are properties where the tenant and user name is not set

**Returns**: [<code>Property</code>](#Property) - the property found or null if not found  


| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |


* * *

<a name="getGlobalPropertyValue"></a>

## getGlobalPropertyValue(propertyKey, propertyType) ⇒ <code>String</code>
Returns the value of the global property with the given key and type<br>
Global properties are properties where the tenant and user name is not set

**Returns**: <code>String</code> - the value of the property found or null if not found  


| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |


* * *

<a name="getProperties"></a>

## getProperties(propertyKey, [propertyType], [tenantName], [userName]) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Property&gt;</code>](#Property)
Returns all properties with the given key and type, optional tenant and user name<br>

If tenantName is not provided, it will not be queried; if a null value is provided, only global properties are returned<br>
If userName is not provided, it will not be queried; if a null value is provided, only tenant wide properties are returned<br>



| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | can contain % placeholders for like searches |
| [propertyType] | <code>String</code> | has to match exactly |
| [tenantName] | <code>String</code> | has to match exactly |
| [userName] | <code>String</code> | has to match exactly |


* * *

<a name="getPropertiesByType"></a>

## getPropertiesByType(propertyType, [tenantName], [userName]) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Property&gt;</code>](#Property)
Returns all properties of the given type, optional tenant and user name<br>

If tenantName is not provided, it will not be queried; if a null value is provided, only global properties are returned<br>
If userName is not provided, it will not be queried; if a null value is provided, only tenant wide properties are returned<br>



| Param | Type | Description |
| --- | --- | --- |
| propertyType | <code>String</code> | has to match exactly |
| [tenantName] | <code>String</code> | has to match exactly |
| [userName] | <code>String</code> | has to match exactly |


* * *

<a name="getProperty"></a>

## getProperty(propertyKey, propertyType, [tenantName], [userName]) ⇒ [<code>Property</code>](#Property)
Returns the property with the given key and type or null if not found<br>
All parameters given need to match exactly

**Returns**: [<code>Property</code>](#Property) - the property found or null if not found  


| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |
| [tenantName] | <code>String</code> | the tenant name for which this property is stored |
| [userName] | <code>String</code> | the user name for which this property is stored |


* * *

<a name="getTenantProperty"></a>

## getTenantProperty(propertyKey, propertyType) ⇒ [<code>Property</code>](#Property)
Returns the tenant wide property with the given key and type for the tenant set via <code>setUserName()</code><br>
Tenant wide properties are properties where the user name is not set

**Returns**: [<code>Property</code>](#Property) - the property found or null if not found  


| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |


* * *

<a name="getTenantPropertyValue"></a>

## getTenantPropertyValue(propertyKey, propertyType) ⇒ <code>String</code>
Returns the value of the tenant wide property with the given key and type for the tenant set via <code>setUserName()</code><br>
Tenant wide properties are properties where the user name is not set

**Returns**: <code>String</code> - the value of the property found or null if not found  


| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |


* * *

<a name="getUserProperty"></a>

## getUserProperty(propertyKey, propertyType) ⇒ [<code>Property</code>](#Property)
Returns the property with the given key and type for the user set via <code>setUserName()</code>

**Returns**: [<code>Property</code>](#Property) - the property found or null if not found  

**Example&lt;pre&gt;**: function onShow(firstShow, event) {
	var propertyKey = application.getSolutionName() + "-" + controller.getName() + "-" + elements.table.getName();
	var columnState = scopes.svyProperties.getUserProperty(propertyKey, 'table-state');
	
	// restore the ng-grid state 
	if (columnState) elements.table.restoreColumnState(columnState.getPropertyValue());
}
</pre>  

| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |


* * *

<a name="getUserPropertyValue"></a>

## getUserPropertyValue(propertyKey, propertyType) ⇒ <code>String</code>
Returns the value of the property with the given key and type for the user set via <code>setUserName()</code>

**Returns**: <code>String</code> - the value of the property found or null if not found  

**Example&lt;pre&gt;**: function onShow(firstShow, event) {
	var propertyKey = application.getSolutionName() + "-" + controller.getName() + "-" + elements.table.getName();
	var columnState = scopes.svyProperties.getUserPropertyValue(propertyKey, 'table-state');
	
	// restore the ng-grid state 
	if (columnState) elements.table.restoreColumnState(columnState);
}
</pre>  

| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |


* * *

<a name="getVersion"></a>

## getVersion() ⇒ <code>String</code>
Gets the version of this module

**Returns**: <code>String</code> - the version of the module using the format Major.Minor.Revision  


* * *

<a name="setGlobalProperty"></a>

## setGlobalProperty(propertyKey, propertyType, value) ⇒ [<code>Property</code>](#Property)
Sets the given value to the global property with the given key and type or creates a new property if not found<br>
Global properties are properties where the tenant and user name is not set



| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |
| value | <code>String</code> | the string value of the property |


* * *

<a name="setProperty"></a>

## setProperty(propertyKey, propertyType, value, userName, tenantName) ⇒ [<code>Property</code>](#Property)
Sets the given value to the property with the given key and type or creates a new property if not found



| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |
| value | <code>String</code> | the string value of the property |
| userName | <code>String</code> | the user name for which this property is stored |
| tenantName | <code>String</code> | the tenant name for which this property is stored |


* * *

<a name="setTenantProperty"></a>

## setTenantProperty(propertyKey, propertyType, value) ⇒ [<code>Property</code>](#Property)
Sets the given value to the tenant wide property with the given key and type or creates a new property if not found<br>
Tenant wide properties are properties where the user name is not set



| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |
| value | <code>String</code> | the string value of the property |


* * *

<a name="setUserName"></a>

## setUserName(userName, [tenantName])
Sets the user and tenant name for the logged in user<br>
Both are used in all convenience methods to get or set properties for the user or the tenant<br>
When svySecurity is used, this is called automatically after login



| Param | Type | Description |
| --- | --- | --- |
| userName | <code>String</code> | the name of the active user for which user related properties are stored |
| [tenantName] | <code>String</code> | the name of the tenant of the active user |

**Example**  
```js
<pre>
function onSolutionOpen(arg, queryParams) {
  // don't set the tenant if the solution doesn't support multi-tenancy
  // scopes.svyProperties.setUserName(loggedUserName);

  scopes.svyProperties.setUserName(loggedUniqueUserName, loggedUniqueTenantName);
}
</pre>
```

* * *

<a name="setUserProperty"></a>

## setUserProperty(propertyKey, propertyType, value) ⇒ [<code>Property</code>](#Property)
Sets the given value to the user property with the given key and type or creates a new property if not found


**Example&lt;pre&gt;**: //persist the state of the NG Grid as user property  
function onColumnStateChanged(columnState) {
	 var propertyNameSpace = application.getSolutionName() + "-" + controller.getName() + "." + elements.table.getName();	
	 scopes.svyProperties.setUserProperty(propertyNameSpace, 'table-state', columnState);
}
</pre>  

| Param | Type | Description |
| --- | --- | --- |
| propertyKey | <code>String</code> | the identifier for the property |
| propertyType | <code>String</code> | the type of property (typically an enum value) |
| value | <code>String</code> | the string value of the property |


* * *

