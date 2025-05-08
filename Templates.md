# Template Types
[SubscribedEmail](Email-Template) 

[ForumView](Forum-View-Template)

[Likes](Likes-Template)

[ModEmail](ModEmail-Template)

[PostInfo](PostInfo-Template)

[QuickReply](Quick-Reply-Template) (new in 08.00.00)

[PostActions](PostActions-Template) (new in 08.02.00)

[ReplyEditor](Reply-Form-Template)

[SearchResults](SearchResults-Template) (new in 08.02.00)

[System Template](System-Template)

[TopicEditor](Topic-Form-Template)

[Toolbar](Toolbar-Template)

[ToolbarSearchPopup](ToolbarSearchPopup-Template) (new in 08.01.00)

[TopicActions](TopicActions-Template) (new in 08.02.00)

[TopicResults](TopicResults-Template) (new in 08.02.00)

[TopicSplitButtons](TopicSplitButtons-Template) (new in 08.01.00)

[TopicView](Topic-View-Template)

[TopicsView](Topics-View-Template)

[UserProfile](User-Profile-Template)


# Template Assignment (v9.x and newer)

# Template Assignment (v8.x and prior)
In the Control Pane and Module Settings you can select what Templates the module should use.   

When you select "Default" the default Templates stored in the "\DesktopModules\ActiveForums\config\templates" folder are used. 

 ![Control Panel Select Template](img/ControlPanel-Select-Template.png)
 
The other Templates you can select / create are stored in the database (in the "activeforums_Templates" table).  
When you create a custom template it's better not use the .txt files in the folder mentioned above as they will be overwritten on an upgrade of the module.  

**Beginning with version 8.0, templates are now stored and retrieved from the file system**
See [[Editing Templates|Editing Templates]]

You can however use these to create a new template, although you should realise that you must clear the DNN cache for every change as the file's content is cached for performance reasons.  
When you are done testing, copy the templates to a "custom template" using the template editor. (if you forget this step your work will be lost on the next module upgrade).  

 ![Control Panel](img/ControlPanel-Edit-Template.png)

