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

When using modular import support (Webpack/Browserify/Rollup/CommonJS), angular-permission exports modules `permission`,`uiPermission` and `ngPermission` that can be imported directly into your code:

```javascript
import angular from 'angular';
import uiRouter from 'angular-ui-router';
import {permission, uiPermission} from 'angular-permission';

angular.module('app', [uiRouter, permission, uiPermission]);

...
```When using modular import support (Webpack/Browserify/Rollup/CommonJS), angular-permission exports modules `permission`,`uiPermission` and `ngPermission` that can be imported directly in your code:

```javascript
import angular from 'angular';
import ngRoute from 'angular-route';
import {permission, ngPermission} from 'angular-permission';

angular.module('app', [ngRoute, permission, ngPermission]);

...
```

----------------------------

| **Next to read**: :point_right: [Usage in routes](Usage-in-ng-route-routes) |
| --- |
