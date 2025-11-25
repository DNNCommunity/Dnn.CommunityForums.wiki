# User Mentions

## Mentioning a User

When you are typing in the post editor, type the `@` symbol and (at least) 3 (or more) characters, which are matched against users' display names, and you are presented with a list of one or more users:

<img width="300" height="258" alt="image" src="https://github.com/user-attachments/assets/558fe166-970d-435c-8c7f-f882343ea845" />

After you select the desired user, their DNN avatar and a link to their user profile are inserted into the post:

<img width="436" height="227" alt="image" src="https://github.com/user-attachments/assets/b6a04a0e-136c-4400-8704-2478a380096e" />

## User Mention Notifications

When you are mentioned in a post, you will receive a DNN notification: 

<img width="719" height="387" alt="image" src="https://github.com/user-attachments/assets/8302f263-27ec-4b71-9e97-3221b33777c4" />

There is also a user option where you can disable/enable these notifications:

<img width="595" height="456" alt="image" src="https://github.com/user-attachments/assets/9712175d-b9a1-47b3-b9dc-04181ec4748d" />

## Control Panel / Feature Settings

### Editor Selection

User Mentions are currently powered by some custom plugins for the CKEditor4 HTML editor provided with DNN. We have a new editor option that allows you to select this editor instead of the default DNN editor. 


This editor option is now the default for a new installation, and if you are upgrading, and it was previously set to `Default DNN Editor`, it will change to the new `DNN CKEditor4 plus Forums plugins` option. 

In the control panel, there is now a feature setting that lets you select the "editor" for each forum, forum group, or default for the module (remember that you can have forums inherit from groups, and groups inherit from module defaults, so you might only need to set this for the module defaults and it will flow downward):

<img width="676" height="491" alt="image" src="https://github.com/user-attachments/assets/c03f3431-f170-4a5b-a842-ee110ccbb111" />


### Enable / Disable User Mentions & Setting User Selection

In the forums Features section of the control panel, you can enable/disable mentions. If they are enabled, there are two options you can set:

1. First, you can limit the "visibility" of which users are displayed when selecting users to mention. 

<img width="1418" height="1063" alt="image" src="https://github.com/user-attachments/assets/26d6d205-1ab8-49d3-8ceb-c0dfd89cbc34" />

* Only Friends -- this limits your selection to just those users with which you are "friends"
* Registered Users -- any registered users but neither Administrators nor Super Users
* Registered Users and Administrators but not Super Users
* Everyone -- any registered users plus Administrators plus Super Users

NOTE: for a Forums module instance running in "Social Groups" mode, only members and administrators of the group associated with the forum will be displayed, and this setting is completely ignored.

2. If you've enabled user mentions, you can fine-tune the security to enabled/disable specific roles which can mention other users. 

### User Mentions Security

For new installations, this is enabled for Administrators and Registered Users.
For upgrades, this will be set to match the security for "Edit".

You can then maintain the individual roles in the security matrix; this specifies which user roles can mention other users in a post:
<img alt="image" src="https://github.com/user-attachments/assets/e68dc2cb-60e9-4f0b-a6d4-f0afa99a63e2" />
