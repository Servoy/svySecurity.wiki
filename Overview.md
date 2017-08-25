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

