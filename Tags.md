
# About Tags

Tags are keywords that can be associated to topics to organize them. While the Community Forums and DNN searches across the title and body of topics, having tags allows for special emphasis on particular keywords. 

Note that Tags are defined across the module and are not specific to individual forums or forum groups.

As shown below, tags:
1. can be entered into both the originating post and any subsequent replies
2. from the originating post and subsequent replies are gathered together and associated with the topic (i.e. originating post and any replies) and are then available in Community Forums and DNN search.

<img  alt="image" src="https://github.com/user-attachments/assets/886a7e89-15d6-4cea-9160-ef99d72b401b" />

## Entering tags in posts

To enter a tag in a post, press the `#` key, and enter your tag (without any spaces). If existing tags exist that match yours, you will be presented with a dropdown list from which to select:
<img alt="image" src="https://github.com/user-attachments/assets/b1d007e6-5019-463c-9854-a05770b7f013" />

Additionally, if the posting user has "Tag" permission and enters a new #tag that is not known, it will be added to the list of tags available across the module.

Once you submit your post, the tag will now include a link to the Community Forums search page for that tag (more on that below):

<img alt="image" src="https://github.com/user-attachments/assets/5e9378ae-2bb7-43ae-80fe-3dd5373174dc" />


## Editing tags in posts
Users with "Tag" permission on the topic's forum (see below) can further edit the tags associated with the topic.
<img alt="image" src="https://github.com/user-attachments/assets/7c50469d-1890-4d57-80a0-9beb79375556" />

## Control Panel

### Editor Selection

Tags are currently powered by some custom plugins for the CKEditor4 HTML editor provided with DNN. We have a new editor option that allows you to select this editor instead of the default DNN editor. 

This editor option is now the default for a new installation, and if you are upgrading, and it was previously set to `Default DNN Editor`, it will change to the new `DNN CKEditor4 plus Forums plugins` option. 

In the control panel, there is now a feature setting that lets you select the "editor" for each forum, forum group, or default for the module (remember that you can have forums inherit from groups, and groups inherit from module defaults, so you might only need to set this for the module defaults and it will flow downward):

<img alt="image" src="https://github.com/user-attachments/assets/c03f3431-f170-4a5b-a842-ee110ccbb111" />


### Security


Two aspects of security are related to tags:

<img  alt="image" src="https://github.com/user-attachments/assets/a6a542ea-452c-43d1-9c66-2741b304bfdf" />

- First, any user with "Edit" permission can _use_ tags when creating a post, whether it is a new topic, or replying to an existing topic.
- Second, any user with "Tag" permission has two additional features:
  - As explained above, any time they enter a new #tag that is not known, it will be added to the list of tags available across the module
  - In addition, users with "Tag" permission also see an additional panel on the topic itself, where they can also add/remove tags:
    <img  alt="image" src="https://github.com/user-attachments/assets/925e18a5-8f26-41ea-a0b1-9e438da8c385" />

### Managing Tags

Users with Administrator access to the Community Forums Control Panel can manage tags that are available across the module:

<img alt="image" src="https://github.com/user-attachments/assets/9181e9c6-9b95-424c-92b5-622181947962" />


To add or edit a tag, just type in the keyword, change the tag name and click Save. This will change the name of the tag across all forums / topics in which it is used. If you delete a tag, it will be deleted from the associated topic (although the original content of the post itself will not change).

<img alt="image" src="https://github.com/user-attachments/assets/31d534a1-36b5-40c1-8082-24c884a5f11f" />

## Tags and Search

### Community Forums

Tags are integrated into Community Forums search:

<img alt="image" src="https://github.com/user-attachments/assets/519c0998-0737-4209-b17d-83c1d47b4224" />

<img alt="image" src="https://github.com/user-attachments/assets/28b84d69-0e64-40f9-84d9-f90e0f5e59d5" />


### DNN Search

Tags are also integrated into DNN Search:
<img  alt="image" src="https://github.com/user-attachments/assets/449c96cf-6cf0-44b5-8a0d-302e5038c62c" />

See also: [DNN Search Integration](DNN-Search-with-Forums).