
# Editor Selection

In the control panel, there is now a feature setting that lets you select the "editor" for each forum, forum group, or default for the module (remember that you can have forums inherit from groups, and groups inherit from module defaults, so you might only need to set this for the module defaults and it will flow downward):

<img width="763" height="216" alt="image" src="https://github.com/user-attachments/assets/a79ee173-68fc-4402-9cf9-f83e57b245d4" />


The default TextBox is very simple and easy to use; however, other options provide more flexibility with formatting and HTML input. 
While you can also use the Default DNN editor, these additional options support [#tags](Tags) and [@usermentions](User-Mentions):

## Forums-Delivered TipTap editor 
<img width="787" height="366" alt="image" src="https://github.com/user-attachments/assets/a5736f2f-2990-4b36-93cf-61ec64a536e4" />

## DNN CKEditor4 plus Forums plugins

<img width="1552" height="444" alt="image" src="https://github.com/user-attachments/assets/7f64b8d5-87f3-4e15-b6b2-6cf7ffed576e" />

---

[#tags](Tags) and [@usermentions](User-Mentions) are powered by either our TipTap-based editor or some custom plugins we install for the CKEditor4 HTML editor provided with DNN. We have a new editor option that allows you to select one of these editors instead of the default DNN editor. 

If you are upgrading, and it was previously set to `Default DNN Editor`, it will change to the new `DNN CKEditor4 plus Forums plugins` option. 
For new installations, the `Forums-delivered TipTap Editor` option is the default.
