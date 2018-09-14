**The group system is a way for administrators to sort and email contacts.**

## Types of Groups
- System Groups - Membership is defined by the application
  - Administrators. Currently anyone whose account is activated will be put in this group. Anyone who is deactivated should lose access to this group. The administrator's group can be used by the system to send notifications that require their attention.
  - Subscribers. This is populated by the system when someone fills out the "Subscribe" form. Currently there is no way to remove someone from this group. Later on when emails are completed subscribers will be able to remove themselves from this group.

- Custom Groups - These groups can be defined by Administrators. They can be given a name, avatar and have members manually added or removed.

### Creating Groups
Administrators can create groups on the [Group Management](http://f4k.localhost/a/group-management) page. When editing or creating a custom group the administrator can set a group icon. If they do not do this, the icon will be the default system icon. There is a `custom_icon` boolean that is set during this process. In the blade a turnery operator determines if the group icon or default icon is displayed. **At this time, icons are meaningless, but they allow groups to be more easily recognised by administrators.**

### Refreshing Group Icons in Storage
The default group icon, '0.png', is stored within `/storage/app/private/images`, and changes to this image are tracked with Git.

To clear all custom icons from within the public storage directory, execute the command `php artisan image:purge`. If you wish to reset the default group icon, enter 'Y' at the prompt. 

If you want to refresh default icons whilst leaving custom icons in place, execute the command `php artisan image:default`.

***

Group Membership is programmatically handled by the *Groupable* trait. For more information see the documentation below. 

***

# Groupables
The trait 'Groupable' is added to all classes that are to be added to groups. Currently, this includes:
- Users
- Applicants 
- Sponsors
- Subscribers
- Contacts (i.e. people who do not fit into any other category)

*Please note: The contenders class has been excluded deliberately. Contenders can be identified as applicants whose isContender() function returns true.*

## Groupable Trait Features
The groupable trait brings the following features to any $groupable object:

- $groupable->addToGroup($groupId) - returns void
- $groupable->removeFromGroup($groupId) - returns void
- $groupable->groups - returns Eloquent collection of group objects

*Please note that on '->groups' you should not have any parentheses (), as this is accessed as a property rather than a method. The use of parentheses may have unintended results*

## Adding to a group
To add a groupable object to a group, retrieve the object, then call the addToGroup() function and pass it the id of the group.

If the groupable is already a member of this group, it will not be added again.

## Removing from a group.
To remove a groupable object from a group, retrieve the object, then call the removeFromGroup() function and pass it the id of the group. If the groupable being removed is a 'Contact' type, the application will delete this Contact from the database if it is no longer a member of any groups.

## Viewing a Groupables memberships
To see which groups a groupable belongs to, use `$groupable->groups`.

Example usage: 
```
foreach($groupable->groups as $group){
 echo('Group ID: '.$group->id.' Group Name: '.$group->name);
}
```
# Groups
## Retrieving all members of a group
To retrieve all members of a group, call the recipients() function. This function returns an array of associative arrays.
Each associative array has three keys:
- 'name'
- 'email'
- 'role'

Example usage:
```
foreach($group->recipients() as $recipient){
   $name = $recipient['name'];
   $email = $recipient['email'];
   $role = $recipient['role'];
}
```
The 'role' value is hardcoded (admin, subscriber, sponsor, applicant) for all groupables except contacts. The contacts 'role' defaults to 'Custom Contact', however the admins could define whatever role they like for custom contacts (e.g. "Red Team Manager" or "Blue Trainer").

**New feature added 9/9/18**

The recipients() method now takes an optional parameter, $removeDuplicates. This defaults to true, in which case duplicate email addresses will automatically be filtered from the returned array. If the calling code sets $removeDuplicates to false, duplicates will not be filtered.

For further assistance, contact Sam J