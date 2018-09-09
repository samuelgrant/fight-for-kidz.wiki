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
To remove a groupable object from a group, retrieve the object, then call the removeFromGroup() function and pass it the id of the group.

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