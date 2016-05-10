Before start
----------------------------

Make sure you are familiar with:
- [Installation guide for angular-route](Installation-guide-for-ng-route) 
- [Usage in angular-route routes](Usage-in-ng-route-routes.md)
- [Managing permissions](Managing-permissions)
- [Manging roles](Managing-roles)  


Overview
----------------------------

1. [Event $stateChangePermissionStart](#statechangepermissionstart)
2. [Event $stateChangePermissionAccepted](#statechangepermissionaccepted)
3. [Event $stateChangePermissionDenied](#statechangepermissiondenied-)

$routeChangePermissionStart
----------------------------

Event broadcasted before start of authorizing.

```javascript
$rootScope.$on('$routeChangePermissionStart',
function(event, nextRoute) { ... });
```

$routeChangePermissionAccepted
----------------------------

Event broadcasted when one of the permissions has been accepted and the route changes successfully.

```javascript
$rootScope.$on('$routeChangePermissionAccepted', function(event, nextRoute) { ... });
```

$routeChangePermissionDenied 
----------------------------

Event broadcasted when the access to the target route is not granted.

```javascript
$rootScope.$on('$routeChangePermissionDenied', function(event, nextRoute) { ... });
```

----------------------------

| **Next to read**: :point_right: [Transition properties](TransitionProperties-object-in-angular-route) |
| --- |
