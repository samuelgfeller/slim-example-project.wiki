Authorization is a process that determines what a user is
allowed to do, based on their role and the specific rules defined in the system.

It's a crucial part of ensuring that users can only perform actions that they are
permitted to do.

## Role-Based Access Control

The project uses role-based authorization, where each user is assigned a role,
and each role has certain permissions.
Users inherit the permissions of their assigned role.
The authorization service classes use these roles and permissions to
determine what actions a user is allowed to perform.

The roles in this project follow a hierarchical structure, where each role has the
permissions of the roles below it. To facilitate authorization, they have a hierarchy
integer value associated. Administrator with the highest privilege has the value 1.
The value increases as the privilege decreases.

| Role             | Description                                                                   | Hierarchy |
|------------------|-------------------------------------------------------------------------------|-----------|
| Administrator    | Has all permissions. Can perform all actions.                                 | 1         |
| Managing Advisor | Is allowed to perform almost all actions. Can manage users with a lower role. | 2         |
| Advisor          | Can perform all actions Newcomers can, plus some others.                      | 3         |
| Newcomer         | Very limited permissions. Can only view clients and notes.                    | 4         |

## Choosing the Authorization Method

There are different ways of performing authorization, but it always involves

* Actions, things that user wants to do such as
  creation, reading, updating, etc.
* User roles (attributed to each user)
* Permission rules that define which roles can perform which actions

User roles are always stored in the database and users are linked to them.

The question is now where should the rules that define which roles can do
which actions be stored and how should they be handled.

The options that I considered were the following.

### 1. Define and handle permissions in service classes

With this method, each module would have authorization service classes.
They would contain functions for each action with the logic that defines
what user role is allowed to do.  
Or more specifically, if the role of the currently authenticated user is permitted
to do the action.

This check is done using `if` statements. The conditions inside the `if` statements
define the rules.

If we want to modify a user and say that only admins or the user himself can do that,
the core of the authorization function would look like this:

```php
$userRole = $this->userRepository->getUserRoleByUserId($loggedInUserId);
// Check if the authenticated user is admin or if he's trying to modify himself
if ($userRole === UserRole::ADMIN || $loggedInUserId === $userIdToModify) {
    // Update logic
    // return;
}
throw new ForbiddenException('Not allowed to update user.');
```

This allows a very fine-grained control over the authorization rules. Very specific
rules can be defined and changed quickly and easily.
Rules can be defined very efficiently and effectively with only the strict
necessary logic.

It does, however, couple the authorization rules with the source code,
so when the rules change, the application code has to be changed.
This makes this authorization system as a whole
not very flexible in production.

With this method, a solid testing strategy that tests every action
with each role is crucial to ensure that the authorization rules are
enforced correctly and no errors were made when changing the rules.

The big downside when thinking scalability is that the administrator cannot specify
the actions that each role is permitted to do in a frontend interface for e.g.

### 2. Store permission rules in database

With this method, the authorization rules would be stored in the database.  
[This article](https://code-boxx.com/php-user-role-management-system/)
explains the concept well. This is an entity relationship diagram from the article:  
<img src="https://github.com/samuelgfeller/slim-example-project/assets/31797204/9c39fddc-768a-4893-92e5-477dd495f60e" width="400">

Every action is described in a table.
Actions can be "create user", "update client status", "read client" etc.  
In another table the action is linked to a role which permits the role to perform
the action.

The source code would then only contain the logic that checks with the database
table if the action is permitted for the role of the currently authenticated user.

That way, the authorization rules are decoupled from the source code and can be
changed and easily adapted for different instances of the application.
This would allow having a frontend interface where the administrator can specify
the actions that each role is permitted to do.

The big downside here is that the table with actions can become huge quickly,
especially when the rules are very specific. When, for instance, different roles
are allowed to mutate different fields of the same resource.

It is hard to keep an overview and especially create a concept that keeps things
neat, maintainable and testable.

### Decision

When I tried the second method with permissions stored in the database,
it was quickly very clear that I'd go with the first option.

One frequent case is when a user with an inferior role is not allowed to
change all columns from a table. E.g. authenticated user with role Advisor is
allowed to change the name of a client but not its `client_status_id` and `user_id`,
except if he's the owner (by being linked with `user_id`).

This would require so many columns in the table with actions and such a well-thought
through concept; I don't think I'd be able to come up with something I'd be
satisfied with. I suspect that it's not even possible to keep things clean
and simple with that method.

The first method is much more lightweight and effective as only the strictly
needed logic (complexity) can be implemented.
I have a testing method that makes it relatively easy to test the actions
with each role.

If one day, different customers that use the same application code want to have
different authorization rules, I'll have to extract the authorization rule logic
from the core of the application code and replace it with interfaces.
Each application instance can then implement their own authorization methods.

## Authorization with Service Classes

### Permission verifiers

Permission verifiers are the service classes that contain the
logic related to enforcing authorization rules.

Each module has its own permission verifier that typically contains the
following functions:

* `isGrantedToCreate()`
* `isGrantedToRead()`
* `isGrantedToUpdate()`
* `isGrantedToDelete()`

Optionally, there may be additional functions for more specific actions.

For the sake of [SRP](https://github.com/samuelgfeller/slim-example-project/wiki/Single-Responsibility),
each function could be extracted into its own class, especially if they 
grow big with sophisticated rules and to reduce complexity, they can be split into 
smaller functions.

Each of the above-mentioned functions returns a boolean value that indicates
if the user is allowed to perform the action or not.

### Core of the permission verifier methods

To define the rules, the user role and hierarchy of the currently authenticated user
is needed as well as all user roles hierarchies mapped by their name.

The domain layer should not have access to the session, so the authenticated user id
is identified in a middleware that populates the `UserNetworkSessionData` DTO which is
[injected](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-Injection)
in the constructor of the permission verifier.

With the id of the authenticated user, the user role hierarchy can be retrieved
from the `UserRoleFinderRepository::getRoleHierarchyByUserId()`.

The user roles hierarchies array can be retrieved with the `getUserRolesHierarchies()`
function of the `UserRoleFinderRepository`.

While defining the rule, the user role name is referenced using a case
of the Enum `UserRole` for improved readability and easier refactoring.
`UserRole::MANAGING_ADVISOR->value` returns the name of the role as a string.

A simple authorization case to check if the authenticated user is granted to read the user
passed as in the first parameter could look like this:

```php
public function isGrantedToRead(?int $userIdToRead = null, bool $log = true): bool
{
    // loggedInUserId retrieved from `UserNetworkSessionData` DTO in the constructor
    if ($this->loggedInUserId) {
        $authenticatedUserRoleHierarchy = $this->userRoleFinderRepository->getRoleHierarchyByUserId(
            $this->loggedInUserId
        );
        // Returns array with role name as key and hierarchy as value [role_name => hierarchy_int]
        // !Lower hierarchy number means higher privileged role
        $userRoleHierarchies = $this->userRoleFinderRepository->getUserRolesHierarchies();
        
        // Only managing advisor and higher privilege are allowed to see other users
        // If the user role hierarchy int of the authenticated user is lower or equal
        // than from the managing advisor -> authorized
        if ($authenticatedUserRoleHierarchy <= $userRoleHierarchies[UserRole::MANAGING_ADVISOR->value]
            // or user wants to view his own profile
            || $this->loggedInUserId === $userIdToRead) {
            return true;
        }
    }
    if ($log === true) {
        $this->logger->notice('User ' . $this->loggedInUserId . ' tried to read user but isn\'t allowed.');
    }
    return false;
}
```

If the authorization fails, the function returns false and logs the attempt.

### Update authorization cases

When updating a resource, it can be a little bit more complex when different roles
are permitted to update different values.

The array with the values to update is passed as a parameter `$valuesToUpdate`.

The best way I found to handle this authorization is to create and populate an array
`$grantedUpdateKeys` with the allowed update columns that the user wants to change.

Then, the last part of the permission verification is a loop that checks that all the values
from `$valuesToUpdate` are in the `$grantedUpdateKeys` array.

If not, there is at least one value that the user is not permitted to update and thus the
authorization fails.

#### Example

Let's take as example the `isGrantedToUpdate()` function of
the `UserPermissionVerifier`.

All users are permitted to update the basic data (name, email, etc.) of their own profile.  
Only Admins and Managing advisors can update other users. Admins can change all values of
every user. Managing advisors too can change all values but only if the user role of the
user they want to update is Advisor or inferior.

```php
public function isGrantedToUpdate(array $userDataToUpdate, string|int $userIdToUpdate, bool $log = true): bool 
{
    $grantedUpdateKeys = [];
    $authenticatedUserRoleHierarchy = $this->userRoleFinderRepository->getRoleHierarchyByUserId(
        $this->loggedInUserId
    );
    $userToUpdateRoleData = $this->userRoleFinderRepository->getUserRoleDataFromUser((int)$userIdToUpdate);
    // Returns array with role name as key and hierarchy as value [role_name => hierarchy_int]
    // !Lower hierarchy number means higher privileged role
    $userRoleHierarchies = $this->userRoleFinderRepository->getUserRolesHierarchies();
   
    // Only managing advisor or higher privileged can change users
    if ((($authenticatedUserRoleHierarchy <= $userRoleHierarchies[UserRole::MANAGING_ADVISOR->value]
                // but only if user to change is advisor or lower
                && $userToUpdateRoleData->hierarchy >= $userRoleHierarchies[UserRole::ADVISOR->value])
            // if user role is higher privileged than managing advisor (admin) -> authorized
            || $authenticatedUserRoleHierarchy < $userRoleHierarchies[UserRole::MANAGING_ADVISOR->value])
        // or if the user edits his own profile
        || $this->loggedInUserId === (int)$userIdToUpdate
    ) {
        // Things that managing advisor and owner user are allowed to change
        // General data is the "main" data like first name, last name and email
        $grantedUpdateKeys[] = 'general_data';
        $grantedUpdateKeys[] = 'first_name';
        $grantedUpdateKeys[] = 'surname';
        $grantedUpdateKeys[] = 'email';
        $grantedUpdateKeys[] = 'password_hash';
        $grantedUpdateKeys[] = 'theme';
        $grantedUpdateKeys[] = 'language';
        
        // Things that only managing_advisor and higher privileged are allowed to change
        // If the user is managing advisor we know by the parent if-statement that the user to change has not higher
        // role than advisor
        if ($authenticatedUserRoleHierarchy <= $userRoleHierarchies[UserRole::MANAGING_ADVISOR->value]) {
            $grantedUpdateKeys[] = 'status';
            // Check that authenticated user is granted to attribute role if the key is in the data to update
            if (array_key_exists('user_role_id', $userDataToUpdate) 
            && $this->userRoleIsGranted(
                $userDataToUpdate['user_role_id'],
                $userToUpdateRoleData->id,
                $authenticatedUserRoleHierarchy,
                $userRoleHierarchies
            ) === true) {
                $grantedUpdateKeys[] = 'user_role_id';
            }
        }
    }
    // Check that the data that the user wanted to update is in $grantedUpdateKeys array
    foreach ($userDataToUpdate as $key => $value) {
        // If at least one array key doesn't exist in $grantedUpdateKeys it means that user is not permitted
        if (!in_array($key, $grantedUpdateKeys, true)) {
            if ($log === true) {
                $this->logger->notice(
                    'User ' . $this->loggedInUserId . ' tried to update user but isn\'t allowed to change' .
                    $key . ' to "' . $value . '".'
                );
            }
            return false;
        }
    }
    // All keys in $userDataToUpdate are in $grantedUpdateKeys
    return true;
}
```

These functions are called to verify if the user is allowed to perform an action.


## Get privilege level in anticipation for frontend

Actions are usually initiated by the frontend. The frontend has to know what actions the user is allowed to perform
to display the correct elements (buttons, links, dropdown values, fields etc.).

Frontend templates should remain independent of domain service classes, including permission verifiers. 
The backend should handle the task determining permissions, and then relay this information to the frontend.

### Privilege Enum
When the permission is linked to a specific ressource, a `Privilege.php` Enum case is added to the
["result object"](https://github.com/samuelgfeller/slim-example-project/wiki/Domain#result-dto-containing-aggregate-data) 
in the backend before it is passed to the template renderer or returned as JSON response.

The content of the `Privilege` Enum depends on the use cases of the application.
In this project, the following cases are relevant:
```php
// The case values are the first letter of the privilege name.
// These are returned on a JSON Ajax request and used by the frontend to determine if the user has
// a certain privilege because javascript doesn't have access to the hasPrivilege() function.
// For instance, if update privilege is required, the client will check if privilege value contains "U".

// No rights
case NONE = 'NONE';
// Allowed to read 
case READ = 'R';
// Allowed to read and create 
case CREATE = 'CR';
// Allowed only to create (needed when the user is not allowed to see hidden notes but may create some)
case ONLY_CREATE = 'C';
// Allowed to read, create and update
case UPDATE = 'CRU';
// Allowed to read, create, update and delete
case DELETE = 'CRUD';
```

### Set privilege level for resource or column

The classes that are responsible for checking each action and returning the appropriate
privilege are called "privilege determiner".

For the client module, the service class that handles this is called `ClientPrivilegeDeterminer`.  
The function `determineMutationPrivilege` accepts two parameters `$clientOwnerId` and optionally `$column`.

If the column is specified, the update privilege level for the specific column is checked; 
otherwise the privilege for the entire resource is evaluated. 

The function checks for the highest required privilege (which is _"delete"_) and if granted, it
returns early as that means that the user is also allowed to update, create and also read the resource.  
If the highest privilege is not granted, the function continues to check for the next highest privilege 
(_"update"_) and so on.

If permissions are not hierarchical like this, the logic of the function has to be 
adapted to that specific use-case (see `UserPrivilegeDeterminer`).

File `src/Domain/Client/Service/Authorization/ClientPrivilegeDeterminer.php`
```php
public function determineMutationPrivilege(?int $clientOwnerId, ?string $column = null): Privilege
{
    // Check first against the highest privilege, if allowed, directly return otherwise continue down the chain
    if ($this->clientAuthorizationChecker->isGrantedToDelete($clientOwnerId, false)) {
        return Privilege::DELETE;
    }
    if ($column !== null
        // Column value does not matter, only the key
        && $this->clientAuthorizationChecker->isGrantedToUpdate([$column => 'value'], $clientOwnerId, false)
    ) {
        return Privilege::UPDATE;
    }
    // Other checks for "create" and "read" if needed
    // Default no privilege
    return Privilege::NONE;
}
```
The service classes responsible for preparing the data that will be transmitted to the frontend
can call the `determineMutationPrivilege` function and set the privilege level in the result DTO
(or elsewhere).   
If privileges vary for different fields, multiple `privilege` attributes can be added to the DTO.
E.g. `UserResultData` has a `generalPrivilege`, a `userRolePrivilege` and a `$statusPrivilege` attribute.

The awesome thing with this entire authorization method is that it is highly use-case specific. 
There is no boilerplate code. The logic is only as complex as it needs to be.

## Verify privilege level in the frontend
In this project, resources from the backend may be displayed in the frontend either through the
[PHP-View](https://github.com/slimphp/PHP-View) template renderer or via JSON Ajax requests.

### `hasPrivilege` function in `Privilege` Enum
The `Privilege` Enum contains a `hasPrivilege` function that accepts a `$requiredPrivilege`
parameter and returns a boolean value indicating if the user has the required privilege.

The `Privilege` Enum cases follow a hierarchical order, so if the user has the privilege to delete a resource, 
he also has the privilege to update, create and read it.   
If the user has the privilege to update a resource, he also has the privilege to create and read it and so on.

If that is not the case (as it is in this project for the `CREATE` privilege), an additional case has to be
added to the Enum and the `hasPrivilege` function has to return the correct boolean value accordingly.

File: `src/Domain/Authorization/Privilege.php`
```php
public function hasPrivilege(Privilege $requiredPrivilege): bool
{
    // Return have values correspond to the letters of the privilege cases' values
    return match ($requiredPrivilege) {
        // Privilege READ is true if $this is either READ, CREATE, UPDATE or DELETE
        self::READ => in_array($this, [self::READ, self::CREATE, self::UPDATE, self::DELETE], true),
        self::CREATE => in_array($this, [self::CREATE, self::ONLY_CREATE, self::UPDATE, self::DELETE], true),
        // Privilege CREATE does not always guarantee that the user has READ privilege hence the ONLY_CREATE case
        self::ONLY_CREATE => in_array($this, [self::CREATE, self::ONLY_CREATE], true),
        self::UPDATE => in_array($this, [self::UPDATE, self::DELETE], true),
        self::DELETE => $this === self::DELETE,
        self::NONE => true,
    };
}
```

### Check privilege in PHP template renderer
An amazing benefit of PHP-View is that we can directly call PHP functions in the template files.
Resources that should be displayed in the fronted are passed to the template file via PhpRenderer
 attributes, usually as data objects that contain a privilege attribute that contains the Enum case
of the privilege level.

The template can now decide if it displays a "delete" button for instance, by calling `hasPrivilege(Privilege::DELETE)` 
function on the `privilege` attribute of the given resource DTO. 

#### Example
Let's take the "delete user" use-case. An instance of the `UserResultData` DTO is passed to the view in the `$user`
attribute. 

File `templates/user/user-read.html.php`
```php
<?php
// If the attribute generalPrivilege is privileged enough to delete, display delete button
if ($user->generalPrivilege->hasPrivilege(Privilege::DELETE)) { ?>
    <button class="btn btn-red" id="delete-user-btn">Delete user</button>
    <?php
} ?>
```

The same mechanism is used to display an edit icon on the field values that may or may not be updated, 
to enable or disable select dropdowns or to display create buttons.

### Check privilege in Javascript
When a resource is fetched via Ajax, the PHP Enum instance cannot be sent to the client.

The privilege level is transmitted via the letters of the `Privilege` Enum case value.

A response from the server may look like this:
```json
{
    "id": 1,
    "message": "This is a note.",
    "privilege": "CRU"
}
```
The letters "CRU" are transmitted, which means that the authenticated user is allowed to
create, read and update the note.

Now the frontend can check if the user has the required permission by checking if the 
"privilege" value contains the required letter corresponding to the action.

#### Example
The "delete note" use-case. Could look like this:
 
```js
const note = noteJsonFromResponse;

noteContainer.insertAdjacentHTML('beforeend', 
    // Html code for note
    // ...
    ${/* Show delete button if user has required privilege */ 
        note.privilege.includes('D') ? 
        `<img class="btn-above-note delete-note-btn" alt="delete" 
            src="assets/general/general-img/del-icon.svg">` : ''
    }
    // ...
);
```

## Defining Permissions
It is imperative to have a document that defines the permissions for each user role.

This is to have a clear overview of what every user role is allowed to do and what is forbidden.

For the back and forth with the customer, a checklist is a practical format.

<details>
<summary><h3>Configuration for this project</h3></summary>

The rule configuration for this project is simplified consisting primarily of rules that vary between user roles.
A rule might relate to a single action and a specific field of a resource, 
or cover multiple actions.   
It is as fine-grained as needed for the moment but can be extended if needed. 

**Newcomer**
- ⬜ Create Newcomer
- ⬜ Modify Newcomer
- ⬜ Delete Newcomer
- ⬜ Change Newcomer to the advisor user role
- ⬜ Modify Advisor
- ⬜ Delete Advisor
- ⬜ Change Advisor User Role (back to newcomer)
- ⬜ Manage Advisor (create, modify, delete)
- ⬜ Manage Managing Advisor and higher (create, modify, delete)


- ⬜ Create Client
- ✅ View Clients not assigned to oneself
- ✅ View Clients assigned to oneself
- ⬜ Assign Client to a User
- ⬜ Change Client Status when assigned to oneself
- ⬜ Change Client Status when not assigned to oneself
- ⬜ Modify Client personal info (Tel, Email, Location, Name, Main Note) when assigned to oneself
- ⬜ Modify Client personal info (Tel, Email, Location, Name, Main Note) when not assigned to oneself
- ⬜ Delete Client when assigned to oneself
- ⬜ Delete Client when not assigned to oneself
- ⬜ View Deleted Clients


- ✅ Record/Modify/Delete Notes for the Client
- ⬜ Mark Note as Confidential
- ⬜ View Confidential Note/Main Note
- ✅ View Notes from Other Users
- ⬜ Modify/Delete Notes from Other Users
- ⬜ View Deleted Notes


- ⬜ View User Activity (History)

**Advisor**
- ⬜ Create Newcomer
- ⬜ Modify Newcomer
- ⬜ Delete Newcomer
- ⬜ Change Newcomer to the advisor user role
- ⬜ Modify Advisor
- ⬜ Delete Advisor
- ⬜ Change Advisor User Role (back to newcomer)
- ⬜ Manage Advisor (create, modify, delete)
- ⬜ Manage Managing Advisor and higher (create, modify, delete)


- ✅ Create Client
- ✅ View Clients not assigned to oneself
- ✅ View Clients assigned to oneself
- ⬜ Assign Client to a User
- ✅ Change Client Status when assigned to oneself
- ⬜ Change Client Status when not assigned to oneself
- ✅ Modify Client personal info (Tel, Email, Location, Name, Main Note) when assigned to oneself
- ✅ Modify Client personal info (Tel, Email, Location, Name, Main Note) when not assigned to oneself
- ⬜ Delete Client when assigned to oneself
- ⬜ Delete Client when not assigned to oneself
- ⬜ View Deleted Clients


- ✅ Record/Modify/Delete Notes for the Client
- ✅ Mark Note as Confidential
- ✅ View Confidential Note/Main Note
- ✅ View Notes from Other Users
- ⬜ Modify/Delete Notes from Other Users
- ⬜ View Deleted Notes


- ⬜ View User Activity (History)

**Managing Advisor**
- ✅ Create Newcomer
- ✅ Modify Newcomer
- ✅ Delete Newcomer
- ✅ Change Newcomer to the advisor user role
- ✅ Modify Advisor
- ✅ Delete Advisor
- ✅ Change Advisor User Role (back to newcomer)
- ⬜ Manage Advisor (create, modify, delete)
- ⬜ Manage Managing Advisor and higher (create, modify, delete)


- ✅ Create Client
- ✅ View Clients not assigned to oneself
- ✅ View Clients assigned to oneself
- ✅ Assign Client to a User
- ✅ Change Client Status when assigned to oneself
- ✅ Change Client Status when not assigned to oneself
- ✅ Modify Client personal info (Tel, Email, Location, Name, Main Note) when assigned to oneself
- ✅ Modify Client personal info (Tel, Email, Location, Name, Main Note) when not assigned to oneself
- ✅ Delete Client when assigned to oneself
- ✅ Delete Client when not assigned to oneself
- ✅ View Deleted Clients


- ✅ Record/Modify/Delete Notes for the Client
- ✅ Mark Note as Confidential
- ✅ View Confidential Note/Main Note
- ✅ View Notes from Other Users
- ✅ Modify/Delete Notes from Other Users
- ✅ View Deleted Notes


- ✅ View User Activity (History)

**Administrator**
- ✅ Create Newcomer
- ✅ Modify Newcomer
- ✅ Delete Newcomer
- ✅ Change Newcomer to the advisor user role
- ✅ Modify Advisor
- ✅ Delete Advisor
- ✅ Change Advisor User Role (back to newcomer)
- ✅ Manage Advisor (create, modify, delete)
- ✅ Manage Managing Advisor and higher (create, modify, delete)


- ✅ Create Client
- ✅ View Clients not assigned to oneself
- ✅ View Clients assigned to oneself
- ✅ Assign Client to a User
- ✅ Change Client Status when assigned to oneself
- ✅ Change Client Status when not assigned to oneself
- ✅ Modify Client personal info (Tel, Email, Location, Name, Main Note) when assigned to oneself
- ✅ Modify Client personal info (Tel, Email, Location, Name, Main Note) when not assigned to oneself
- ✅ Delete Client when assigned to oneself
- ✅ Delete Client when not assigned to oneself
- ✅ View Deleted Clients


- ✅ Record/Modify/Delete Notes for the Client
- ✅ Mark Note as Confidential
- ✅ View Confidential Note/Main Note
- ✅ View Notes from Other Users
- ✅ Modify/Delete Notes from Other Users
- ✅ View Deleted Notes


- ✅ View User Activity (History)

</details>