The **svySecurity** module is designed to provide a complete security-related functionality required by all modern business applications in an easy to learn and use format. It can be used as a complete replacement of the classic Servoy security functionality and includes additional features that provide out-of-the-box solutions for most security-related application needs. Some of these are: 
* multi-tenancy security for modern cloud-based SaaS solutions
* role-based permissions for easy yet powerful and flexible security configuration
* no password/token access for "self administration" tasks like forgotten passwords or integration with outside applications like embedded links for accessing reports or other content without compromising the security of the application
* detailed live and historical tracking of application access and usage duration

### The **svySecurity** model

The **svySecurity** model is comprised of several classes which are organized in specific relations to implement the common security tasks required by most applications.

![svySecurity model](images/svySecurityModel.png)

**Permissions** are application-specific descriptors of what parts of the application or its functionality are subject to security restrictions. The permissions are defined by the application developers at design-time and represent things like "can access Form A" or "can delete data from Table B" or "can perform Action C". The permissions are then used at run-time to change the application UI or behavior depending on the user. For example user A may be able to edit data in a specific field while for user B the same field could be disabled/read-only or even invisible. The same can be applied to any other action or data which a user can perform or access.

**Tenants** in svySecurity are used to segregate security configuration and data. They usually represent a company or other business or legal entity. In large organizations even separate branches or departments may be treated as "tenants". This allows the same application and database to be shared/used by different tenants where each tenant can have its own specific security settings.

**Users** in svySecurity represent individuals that are associated with a specific **tenant**. For example they may be an employee of the company or a client of the company. In addition to the identifying username, users also have passwords which are used by the application to authenticate them.

**Roles** in svySecurity represent sets of permissions associated with access to different parts, functionality or data of the application. The security roles usually have a direct mapping to actual business or functional roles of people or groups of people in a company. Each **tenant** has it own **roles** (similar to how each company or business entity has its own organizational structure). Each **role** can have multiple **permissions** granted to it. The same **permission** may be granted to multiple **roles** at the same time. In addition, **users** can be members of one or multiple **roles**. By adding a **user** as a member of a **role** all **permissions** granted to the role are automatically applied to the user. In svySecurity permissions can be granted **only** to roles. In order to grant specific permissions to a user, the user must be added as a member of the respective roles which have the necessary permissions.

**Sessions** in svySecurity represent individual instances of access to the application by users. A new session is started every time when a user successfully signs into the application and ends when the user signs out. If the application is terminated unexpectedly (for example if the user closes the browser or turns off the computer without signing out of the application first) the user session will remain active for a period of time before being automatically deactivated. The sessions allow the application to provide detailed tracking information of who and when accessed the application, how long the application was used and from what location (IP address).

### User Authentication
The svySecurity module provides several options for user authentication:
* **username/password** - the classing authentication mechanism where the user must provide a valid username and password combination in order to be given access to the application. Due to the multi-tenancy support in svySecurity, a tenant context is also required for this type of authentication. This can be achieved either by providing an option on the UI to specify the tenant associated with the user account or the tenant may be provided as a deep-link argument to the login solution (for example, a common practice is to have a unique URL for each SaaS client). Please note, that svySecurity does not store user passwords. Only unique hashes of passwords are stored by the system which are then used for the svySecurity authentication.
* **access token** - some scenarios may require that a user is given (some) access to the system without specifying a password. The most common example is when the user has forgotten the password. For these cases the svySecurity allows unique, one-time-usage access token to be generated. The token is associated with a specific user account and can be used to access the system. Usually the access in such cases is restricted (for example, allowing the user only to specify a new password). The access token may be generated with a specific validity period after which it will expire automatically. Upon usage the token is automatically deleted. 
* **third-party authentication** - it is possible to use third-party systems for authenticating users (for example, using Facebook, LinkedIn or Google). In this case the svySecurity will not be performing the actual user authentication but will only provide the user context for the application.

To help developers with the common user-authentication tasks the svySecurity includes a base login form which provides all the necessary functionality. Developers only need to extend it and provide the UI to get a fully functional login page. The provided example solution **svySecurityExample** has a reference implementation of such a login page with user/password authentication and resetting forgotten password functionality.

### Security Administration
The API of the svySecurity module provides all the necessary features for implementing robust security management and administration - from creating tenants and users to configuring permissions and user-role membership. The provided example solution **svySecurityExample** includes samples with reference implementation of most security administration tasks. In addition, the svySecurity includes a ready-to-use [**Security Management Console**](Security-Management-Console) which provides out of the box options for managing tenant and user accounts, security configuration, usage statistics and more.

### Securing Your Application
One of the main goals of the svySecurity module is to help developers secure their applications. With the svySecurity module developers can quickly and easily add to their applications robust security features. This can be achieved using the following options:
* Applying security configuration at design time
* Performing run-time security checks
Both options can be used independently or in combination to achieve the desired results.