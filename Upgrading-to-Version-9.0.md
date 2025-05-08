The following details are very important to know before upgrading to version 9.0.  

## Upgrading Through 8.0 & 8.1 & 8.2 (must read)  

First, if you're upgrading from a version earlier than 8.0, you NEED to view the important release note FYI wiki articles below. 

* [What to Know When Upgrading to Commmunity Forums 8.0](Upgrading-to-Version-8.0)  
* [What to Know When Upgrading to Commmunity Forums 8.1](Upgrading-to-Version-8.1) 
* [What to Know When Upgrading to Commmunity Forums 8.2](Upgrading-to-Version-8.2) 

## New Convention-Based Template File Naming 

_(tl;dr if you've never used customized templates with the Forums module, you probably can skip this section...)_

Community Forums 9.0 enhances the way templates are retrieved by using a naming convention of `TemplateName{-suffix}.ascx` where the suffix is assigned to desired forum groups/forums. This eliminates control panel assignments for each forum group and/or forum to specific templates. For example, if you want a customized `TopicsView` template for moderated forums, create a `TopicsView-moderated.ascx` template, and use _moderated_ as the filename suffix for moderated forums.

If in prior versions you had customized templates, you will need to manually handle this migration by:
- determining which forums use which customized templates
- moving those templates to use the proper naming convention and customization suffix
- assigning the suffix to the affected forum groups/forums

It sounds like a lot of work, but it's really simple.

In prior versions, when you wanted to customize a template used in the Forums module, you would copy the existing template (in the control panel) and change it. For example, you might want to put some text on a moderated forum’s “topics view” page, so you create a new template:

![image](https://github.com/user-attachments/assets/aa52bb0c-2274-41a6-801c-e07ff6fc6918)

Then assign it to the desired forum(s) here:
 
![image](https://github.com/user-attachments/assets/863a77de-c1a3-4d2c-9864-a213df5ef885)

The customized template then displays:

![image](https://github.com/user-attachments/assets/3a50feef-f678-47de-a36f-61d72d44cced)

In V9, this changes. You don’t assign individual templates anymore. You just specify an (optional) string as a file name suffix for desired forums or groups.

![image](https://github.com/user-attachments/assets/d3656bd9-edbc-45f9-9eab-287283f96492)

You make your edits directly on the file (using the editor of your choice):
 
![image](https://github.com/user-attachments/assets/f88d24a6-862e-4aaa-92be-59e3e0f86737)

If there’s a matching file, it will get used; if not, it will use the default (for your theme, or if not part of your theme, it will use the module’s defaults)

Without a match,
![image](https://github.com/user-attachments/assets/c1d66b33-b88c-4be9-946a-8e58427c2ad4)
![image](https://github.com/user-attachments/assets/6ec4390f-ee8e-4f97-b772-9a86ad854d01)

With a match,
![image](https://github.com/user-attachments/assets/dbf3ceff-1554-44af-b766-ec39630cff52)
![image](https://github.com/user-attachments/assets/d986f2e4-7047-4401-8d60-59c056a229e1)

This works across all templates. No more database table. No longer necessary to specifically set each template for each forum group and/or forum.

Lastly, if you are working on templates, make sure you turn off template caching, and turn it back on later.
![image](https://github.com/user-attachments/assets/e993ed6a-c85d-4693-bc59-a1577b9fa647)






