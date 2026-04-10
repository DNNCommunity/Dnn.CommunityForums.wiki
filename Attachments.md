Community Forums supports two types of attachments:

## Embedded images

Embedded image attachments are stored within the post's content and can be either dragged-and-dropped or pasted directly into the editor. They are converted into the correct image format and stored in the Portal's file manager.

## Document attachments

Documents are attached in the editor. You can either choose from files on your computer or browse from files that are already existing in your portal.
<img width="1410" height="1309" alt="image" src="https://github.com/user-attachments/assets/20c85960-c117-4cb7-8935-415a5357d3b9" />

Once you've attached, the files are saved when you save the post. For image files, they can be inserted into the content itself, and then become "embedded images" rather than "document attachments".

# Security 

Embedded image attachments are allowed for anyone with "Edit" security.
Document attachments are allowed for anyone with "Attach" security.
For new installations, these are both enabled for Administrators and Registered Users.

You can then maintain the individual roles in the security matrix; this specifies which user roles can attach documents when posting:
<img alt="image" src="https://github.com/user-attachments/assets/4d710de4-7776-4885-a4e5-8e3814950087" />


# Feature Settings

## Editor Selection

Embedded images attachments are currently powered by some custom plugins for the CKEditor4 HTML editor provided with DNN. We have a new editor option that allows you to select this editor instead of the default DNN editor. 

This editor option is now the default for a new installation, and if you are upgrading, and it was previously set to `Default DNN Editor`, it will change to the new `DNN CKEditor4 plus Forums plugins` option. 

In the control panel, there is now a feature setting that lets you select the "editor" for each forum, forum group, or default for the module (remember that you can have forums inherit from groups, and groups inherit from module defaults, so you might only need to set this for the module defaults and it will flow downward):

<img alt="image" src="https://github.com/user-attachments/assets/c03f3431-f170-4a5b-a842-ee110ccbb111" />

## Document Attachment Options
<img  alt="image" src="https://github.com/user-attachments/assets/cdac2351-52b9-4869-9331-3a21b9e16a47" />
_(Note: the "Insert files as tokens" option can be ignored)_

## Embedded Image Size
<img alt="image" src="https://github.com/user-attachments/assets/cc5a2651-2298-4a85-8267-283de9824a8e" />


# Storage Locations
Each post with attachments has a separate folder in the DNN file manager and is separated by the "Module Id" for the forums module, and the "Content Id" of the post. 
<img alt="image" src="https://github.com/user-attachments/assets/1e8c1d50-c0d4-455a-9822-a2a7a375d75c" />
