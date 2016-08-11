Below is written down minimal set of action that has be taken to migrate from 3.x version:

### Services

All services are form now prefixed with `Perm` and usage of it should be updated accordingly:

**permission**:

```javascript
Authorization -> PermAuthorization
PermissionMap -> PermPermissionMap

Permission -> PermPermission
Role -> PermRole

PermissionStore -> PermPermissionStore
RoleStore -> PermRoleStore

PermissionStrategies -> PermPermissionStrategies

TransitionEvents -> PermTransitionEvents
TransitionProperties -> PermTransitionProperties
```

**permission-ng**: 

```javascript
TransitionEvents -> PermTransitionEvents
TransitionProperties -> PermTransitionProperties
```

**permission-ui**: 

```javascript
StateAuthorization -> PermStateAuthorization
StatePermissionMap -> PermStatePermissionMap

TransitionEvents -> PermTransitionEvents
TransitionProperties -> PermTransitionProperties
```
