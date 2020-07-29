# User Tags

This component allows the plugin developer to utilize user tags features inside plugins.

To learn more about use tags please visit:

* [User Tags Management](https://learn.buildfire.com/en/articles/2263580-user-management-how-to-manage-your-app-s-user-tags)

* [Behavioral Tagging](https://learn.buildfire.com/en/articles/466888-how-to-use-behavioral-tags-in-the-tagging-tab)


***

### `buildfire.userTags.assignUserTags (tags <required>, options, callback)`
This function is used to assign a user tag to the current logged-in user on the app side. *(this function only works on widget side)*

*arguments*
* `tag`: A required string array to be assigned to the current logged in user.
tags must match the following cirteria:
  * Begin with $$
  * At least 5 character in length including $$
  * May not contain commas

* `options`: Reserved for future usage. can be passed as null.
* `callback`: A function that is called when the tag is assigned. 
`function(err,data){}`

*example*
``` js
buildfire.userTags.assignUserTags(['$$vip'],null, function(err, result) {
  if (!err) {
    console.log('added tag successfully');
  } else {
    console.error('error adding tags', err);
  }
});

```
***