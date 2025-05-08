# (v8.x and prior)

Starting in version 8, templates are stored in files rather than in the database. Templates can be edited from either the control panel, or by editing the template file specified for each template:
![image](https://user-images.githubusercontent.com/9553126/222483259-60a4b714-5ac3-4057-9bad-f2f710a08812.png)

# (v9 and newer)

In prior versions, when you wanted to customize a template used in the Forums module, you would copy the existing template (in the control panel) and change it. For example, you might want to put some text on a moderated forum’s “topics view” page, so you create a new template:

![image](https://github.com/user-attachments/assets/aa52bb0c-2274-41a6-801c-e07ff6fc6918)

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






