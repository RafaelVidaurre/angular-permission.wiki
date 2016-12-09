Before start
----------------------------

Make sure you are familiar with:
- [Managing permissions](Managing-permissions)   

Overview
----------------------------

1. [Introduction](#before-start)
2. [Defining roles](#defining-roles)
  1. [Individual roles](#individual-roles)
  2. [Multiple roles](#multiple-roles)
3. [Removing roles](#removing-roles)
4. [Getting all role definitions](#getting-all-roles-definitions)

Introduction
----------------------------
By definition a role is a named set of abilities (permissions) by which a specific group of users is identified. 
So for example `USER` or `ANONYMOUS` would be roles and not permissions. We can represent our `USER` role as a group of permissions that the role should be able to perform. For example: `listArticles`, `editArticles` and other custom server/browser validated privileges.    

> :bulb: **Note**   
> It's a good convention to name roles with UPPER_CASE, so roles like `ACCOUNTANT` or `ADMIN` are easier to distinguish from permissions.

Defining roles
----------------------------

### Individual roles

Similarly to permissions we are gonna use here `PermRoleStore` that exposes `defineRole` allowing to define custom roles used by users in your application. 

```javascript
[...]

PermRoleStore
  .defineRole('ROLE_NAME', ['permissionNameA', 'permissionNameB', 'permissionNameC', ...])
  
PermRoleStore
  .defineRole('ROLE_NAME', /*@ngInject*/ function (roleName, transitionProperties) {
        [...]
      });
  });
```

The main difference is that Role definition accepts either array of permissions names that identify role or validation function used similarly like in permissions.

> :bulb: **Note**   
> When defining role with array of permission names, make sure that your permissions will be defined via `PermPermissionStore` method `definePermission`. If not on first state or route check `PermAuthorisation` service will call for their validity, and if they won't be present it might reject authorization, as an effect of not having role.

Validation function are injected with any angular services. There are 2 local injectables available that can be used to implement more complex validation logic.

| Parameter              | Description                                                               | 
| :--------------------- | :------------------------------------------------------------------------ |
| `roleName`             | String representing name of checked role                                  |
| `transitionProperties` | TransitionProperties object storing properties of transited states/routes |


It also have to return one of values to properly represent results:
 
| Validation result      | Returned value             | 
| :--------------------- | :------------------------- |
| Valid                  | [`true`\|`$q.resolve()`]   |
| Invalid                | [`false`\|`$q.reject()`]   |

> :bulb: **Note**   
> You can not define roles on `config` stage of modules.

Usage of `defineRole` is very similar to `definePermission`:

```javascript
PermRoleStore
  // Permission array validated role
  // Library will internally validate if 'listEvents' and 'editEvents' permissions are valid when checking if role is valid   
  .defineRole('ADMIN', ['listEvents', 'editEvents']);  
  
PermRoleStore    
  // Or use your own function/service to validate role
  .defineRole('USER', /*@ngInject*/ function (Session) {        
    return Session.checkSession();
  });
```

### Multiple roles

Service `PermRoleStore` allows you define multiple roles with `defineManyRoles` method. This method accepts `Object` containing keys as a role names and corresponding validators as values. 

```javascript
PermRoleStore    
  // Or use your own function/service to validate role
  .defineManyRoles({
    'AUTHORIZED': /* @ngInject*/ function (Session) { return Session.checkSession(); },
    'USER': ['canReadInvoices']
    'ADMIN': ['canReadInvoices','canEditInvoices','canUploadImages']
  });
```

> :bulb: **Note**   
> This method is highly effective when you fetch role definitions form server together with permissions.   

Removing roles
----------------------------

To remove **all** roles use `clearStore` method:  

```javascript
PermRoleStore.clearStore();
```

Alternatively you can use `removeRoleDefinition` to delete defined role manually:

```javascript
PermRoleStore.removeRoleDefinition('USER');
```

Getting all roles definitions
----------------------------

To get specific role use method `getRoleDefinition`:

```javascript
var role = PermRoleStore.getRoleDefinition('roleName');
```

And to get all roles form `PermRoleStore` use method `getStore`:

```javascript
var roles = PermRoleStore.getStore();
```

----------------------------

| **Next to read**: :point_right: [Controlling access in views](Controlling-access-in-views) |
| --- |