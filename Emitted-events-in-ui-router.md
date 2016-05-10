Before start
----------------------------

Make sure you are familiar with:
- [Installation guide for ui-router](Installation-guide-for-ui-router)
- [Usage in ui-router states](Usage-in-ui-router-states)
- [Managing permissions](Managing-permissions)
- [Manging roles](Managing-roles) 

Overview
----------------------------

1. [Event $stateChangePermissionStart](#statechangepermissionstart)
2. [Event $stateChangePermissionAccepted](#statechangepermissionaccepted)
3. [Event $stateChangePermissionDenied](#statechangepermissiondenied-)

$stateChangePermissionStart
----------------------------

Event broadcasted before start of authorizing.

```javascript
$rootScope.$on('$stateChangePermissionStart', function(event, toState, toParams, options) { ... });
```

$stateChangePermissionAccepted
----------------------------

Event broadcasted when one of the permissions has been accepted and the state changes successfully.

```javascript
$rootScope.$on('$stateChangePermissionAccepted', function(event, toState, toParams, options) { ... });
```

$stateChangePermissionDenied 
----------------------------

Event broadcasted when the access to the target state is not granted.

```javascript
$rootScope.$on('$stateChangePermissionDenied', function(event, toState, toParams, options) { ... });
```

----------------------------

| **Next to read**: :point_right: [Transition properties](TransitionProperties-object-in-ui-router) |
| --- |
