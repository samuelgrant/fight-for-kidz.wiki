# Users
The initial design called for users to be central to most functions of the website including applications for events, table purchases and administration functions. However at the request of the client Dave on August 10th 2018 users have been limited. 

The user system is now limited to administration access only. 

___Sam Grant has expressed concern that this might limit our ability to restrict event applications allowing a site guest to spam the database with records. This could be used to damage, limit access or the overall effectiveness of the application. We will attempt to adjust this by using a google captcha and the standard CSRF protection.  -- 24th August '18___


## Auth & Sessions
Accounts can be registered by using the `/register` route:
-  Email addresses must be unique
-  Passwords require six or more characters
-  User accounts will be inactive and must be activated by another admin before they can access the admin panel.
-  Accounts can be deleted by an admin. There is no UI to re-enable an account. Disabled accounts cannot be used for login and they cannot be re-registered. 

Users can login here `/login`:
- Too many unsuccessful attempts result in the guest being throttled. 
- A successful login will result in an auth session that lasts for 48 hours or until the cookie is cleared by the user. The session will be encrypted. 

Password Resets
- A user can request a password reset here `/password/reset`. 
- Once a user requests a new password they will be sent an email with instructions on resetting their account.

## User Management
The user management system can be accessed by administrators here `/a/user-management`. 

Because we will only have user accounts for administrators this page lists every account. If the user system is ever required for event applications and/or other features we might have to adjust this view to make it easier. 

From left to right:
![User Strip](https://i.imgur.com/yXk7g82.png)

- Name
- Email (mailto link)
- Account status (Active/Inactive - Can the user access the admin pages)
- Updated Timestamp - An easy way to see when the account was last updated.
- Activate/Deactivate - Toggle the account
- Delete Account 


### Limitations
- Any admin can disable or delete the account of any other admin
- Any admin can enable the account of any user.
- Admins cannot disable or delete their own accounts.
- Deleted accounts cannot be undeleted using a GUI. However they can be re-enabled by setting the `deleted_at` field in the database to null.

___Only give admin rights to trusted people.___

## Files or Views of interest
- Database `/database/migrations/CreateUsersTable.php`
- Database `/database/migrations/CreatePasswordResetsTable.php`
- Model `/App/User.php`
- Controller `/App/Http/Controllers/Auth/*`
- Controller `/App/Http/Controllers/Admin/UserManagementController.php`
- Middleware `/App/Http/Middleware/ActiveUser.php`
- Middleware `/App/Http/Middleware/maintenanceModeOverride.php`
- Views `/resources/views/auth/*`
- Views `/resources/view/admin/userManagement.blade.php`

## Unit/Application Testing:
The User model is tested with the UserTest class, using faker generated users created by the UserFactory class. The methods tested are:
- enable()
- disable()

The UsersManagementController methods are NOT tested by this class.

To run all tests, execute `./vendor/phpunit/phpunit/phpunit`