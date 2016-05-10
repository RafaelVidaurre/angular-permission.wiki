Before start
----------------------------

Make sure you are familiar with:
- [Managing permissions](Managing-permissions)
- [Manging roles](Managing-roles) 

Overview
----------------------------

1. [Including dependencies in module](#including-dependencies-in-module)

Including dependencies in module
----------------------------

In order to angular-permission cooperate with your router you should include two modules `permission` and `permission.ng` to your module:

```javascript
angular.module('yourModule', [
  ...
  'ngRoute', 'permission', 'permission.ng', 
  ...
]);
```

----------------------------

| **Next to read**: :point_right: [Usage in routes](Usage-in-ng-route-routes) |
| --- |
