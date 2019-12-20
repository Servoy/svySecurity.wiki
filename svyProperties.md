This wiki provides comprehensive documentation to using the svyProperties module. 

The module is designed to provide a persistent storage for properties (key-value), multi-tenant and multi-user capable, required by all modern business applications in an easy to learn and use format.

Please note the **svyProperties** module is independent from the svySecurity module; it can be used either with or without the **svySecurity** module.

Even if the svyProperties module is used without the svySecurity module, it still requires the **svy_security** database.


# Getting Started

The module is available since Servoy 2019.12; it can be imported into your workspace via the Servoy's Web Package Manager.


### Requirements
* Servoy 2019.12 or later version
* To be successfully imported this module requires an existing or empty database **svy_security**

### Quick start

The svyProperties API can be used to store Global properties, Tenant's properties or User's properties.


In order to store Tenant's and User's proeperties via the API setUserProperty/setTenantProperty make sure to specify the unique user name (or ID) and tenant name (or ID) during the initialization of your application

```
function onSolutionOpen(arg, queryParams) {
   // don't set the tenant if the solution doesn't support multi-tenancy
   // scopes.svyProperties.setUserName(loggedUserName);
 
   scopes.svyProperties.setUserName(loggedUniqueUserName, loggedUniqueTenantName);
}
```


A common use case is to persist the state of the Grid as User's property; when the user will come back to the same Grid he will the state persisted from it's last visit.

```
 //persist the state of the NG Grid as user property  
 function onColumnStateChanged(columnState) {
	 var propertyNameSpace = application.getSolutionName() + "-" + controller.getName() + "." + elements.table.getName();	
	 scopes.svyProperties.setUserProperty(propertyNameSpace, 'table-state', columnState);
}

 function onShow(firstShow, event) {
 	var propertyKey = application.getSolutionName() + "-" + controller.getName() + "-" + elements.table.getName();
	var columnState = scopes.svyProperties.getUserProperty(propertyKey, 'table-state');
	
	// restore the ng-grid state 
	if (columnState) elements.table.restoreColumnState(columnState.getPropertyValue());
  }
```