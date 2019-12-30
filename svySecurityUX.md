Welcome to svySecurityUX!

The svySecurityUX module provides out of the box intuitive templates (served as Servoy forms) for the logged tenant's security-related administration tasks, such as managing users and roles, along with some useful summary and usage statistics.

# Security UX Templates

Note that the provided templates (except for the login form) are relative to the logged tenant; therefore can be accessed only once the tenant's user has logged in. Will be up to you to define and implement access permissions to the tenant's administration templates within your solution.

Below are listed the offered templates of the svySecurityUX module; each template is a Servoy's forms which can be used as-is within your own solution or can be customized by extending the template form or duplicate it. 
Note once you extend or duplicate the form you will be responsible to update and maintain your own form adjusting it to possible changes of future releases.

**Custom Look & Feel**:  the look&feel of the provided templates can be easily customized using the [Servoy Theme].(https://wiki.servoy.com/pages/viewpage.action?pageId=31752222)

### Login Template

The form **svyLoginUX** can be used as login form for your solution; it offers the essentials login functionalities such as password and error checking.

You may extend the form and set your own logo and your own background image in the extended form.

* Verify Tenant and User combination exists
* Check User's Password
* Report login errors

![Login Template](https://content.screencast.com/users/paronne/folders/Jing/media/0f408a71-e17f-4afe-87b4-6a7a63f0ffe7/2019-12-30_1233.png)

### Tenant Template

The tenant template form offers an overview of the logged tenant with the following functionalities:

* Tenant's summary info
* list all existing Roles
* list all existing Users
* Navigate to the tenant's Roles and Users
* Lock/Unlock the tenant
* Edit tenant's display name

![Tenant Template](https://content.screencast.com/users/paronne/folders/Jing/media/684fc87b-2bc0-4e25-b08a-ffddd0b28540/2019-12-30_1237.png)

### Roles Template

The Role template allows to administer all Roles of the logged tenant:

* Create Roles
* Remove Roles
* Assign Permissions to Roles

![Roles Template](https://content.screencast.com/users/paronne/folders/Jing/media/5014f32d-f5b9-4b48-8974-0b242653dbe0/2019-12-30_1237.png)

### Users Template

The Users template allows to administer all Users of the logged tenant:

* Create User
* Remove User
* Assign Roles to Users

![Users Template](https://content.screencast.com/users/paronne/folders/Jing/media/fc500820-6897-4cc6-bdae-2f38513c98f7/2019-12-30_1236.png)

### User Template

The User template offers an overview for any User of the logged tenant:

* User summary info
* Edit display name
* Edit email
* Lock/Unlock user
* Reset password
* List assigned roles

![User Template](https://content.screencast.com/users/paronne/folders/Jing/media/d4c325ac-0da2-44c4-a073-330a25359a0b/2019-12-30_1236.png)

# Getting Started

Include the module svySecurityUX as module of your solution. Security administration templates are available as Servoy forms within the svySecurityUX module.

### (Optional) Login Form

* Create your own login form duplicating the **svyLoginUX** form
* Set the newly created form as loginForm in the properties of your solution (make sure also the check mustAuthenticate is flagged)
* (Optional) change the Servoy logo with your own logo in the newly created form by setting the image media of the _logo_ element (can select any image from the media folder of your solution).

![Create Login Form](https://content.screencast.com/users/paronne/folders/Jing/media/b3de48b2-a63c-4b98-9c79-77034ea19b3a/2019-12-30_1406.png)

![Set solution's login form](https://content.screencast.com/users/paronne/folders/Jing/media/4cc9f1c8-2026-4bbd-a639-c82592c26818/2019-12-30_1412.png)

![Change logo](https://content.screencast.com/users/paronne/folders/Jing/media/3d7c4057-bf34-460d-842c-b8b91ad650a5/2019-12-30_1408.png)
