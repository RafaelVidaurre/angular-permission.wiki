Before start
----------------------------

Make sure you are familiar with:
- [Installation guide for angular-route](Installation-guide-for-ng-route) 
- [Usage in angular-route routes](Usage-in-ng-route-routes.md)
- [Managing permissions](Managing-permissions)
- [Manging roles](Managing-roles)  

Overview
----------------------------

PermTransitionProperties object is angular `Value` structure that if used with angular-route holds properties of the state transition inherited form `$routeChangeStart` event. It can met as parameter in all programmatic available methods in Permission module like: route access `only` and `except`, `redirectTo` used as functions or Permission events where some of the properties are exposed. All of the properties of TransitionProperties are described in the table below:

| Value type    |  Usage                         | 
| :------------ | :----------------------------- |
| `current`     | Source route definition object |
| `next`        | Target route parameters object | 


> :bulb: **Note**   
> As all the values passed to PermTransitionProperties are references to it's original values modification of those is not recommended, because may lead to unpredictable behaviour of angular-route. 