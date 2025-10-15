
Often when posting in a forum, you need to add HTML or XML that you want to render as HTML. Other times you might want to display as code rather than be inherently rendered by the browser. 

We've made some recent improvements to how HTML and XML are rendered so that you can use forum posts for either directly rendering HTML vs. displaying HTML/XML for documenting something in a post. Note that instructing the browser to _not_ render the HTML or XML requires the extra step of wrapping your HTML or XML inside `<code>` and `</code>` tags. We expect to continue improving this process, but in the meantime, here are some examples and tips.

# Entering HTML for rendering

## Using CKEditor in "UI" mode (with full UI)

Using the CKEditor UI, style the HTML as you want it to render; in this example, we're using a "Heading 1" paragraph format and setting a color for some text:

<img width="680" height="221" alt="image" src="https://github.com/user-attachments/assets/8cf2b8f3-f1cd-47b1-b6f2-fe19a3b148e9" />
<img width="706" height="283" alt="image" src="https://github.com/user-attachments/assets/0065fad7-ec4c-4ac3-a523-c88098dec14d" />

After styling, the content displays in the UI editor:

<img width="683" height="222" alt="image" src="https://github.com/user-attachments/assets/e5c10f28-42ca-4831-b1cb-8f531f4d5d8b" />

And once the post is submitted, it will display; note that the CSS defined for CKEditor may differ from the CSS styles defined in your forum instance's [theme](Creating-Themes):

<img width="706" height="278" alt="image" src="https://github.com/user-attachments/assets/170a8384-8488-4551-8cf9-3fae5f5a8289" />

## Using CKEditor in "UI" mode (with limited UI)

If you don't have the style options available in the CKEditor, you need to enter HTML markup directly:

<img width="681" height="187" alt="image" src="https://github.com/user-attachments/assets/1cb33cf6-3f47-4b8e-94fd-a385af93288e" />

And once the post is submitted, it will display; note that the CSS defined for CKEditor may differ from the CSS styles defined in your forum instance's [theme](Creating-Themes):

<img width="718" height="249" alt="image" src="https://github.com/user-attachments/assets/ff1a4770-f290-46bc-9f0d-773bf9711e07" />

## Using CKEditor in "Source" mode (often only available to Administrators)

When entering in the "Source" mode in CKEditor, directly enter the HTML:

<img width="680" height="222" alt="image" src="https://github.com/user-attachments/assets/0186ffbc-07b8-4e05-95c8-8e8c9e74aa6f" />

It will render as entered:

<img width="706" height="278" alt="image" src="https://github.com/user-attachments/assets/170a8384-8488-4551-8cf9-3fae5f5a8289" />

## Using "Quick Reply" box

Directly enter the HTML:

<img width="715" height="249" alt="image" src="https://github.com/user-attachments/assets/fcc7dff7-9fa1-49bf-b536-4ddcd6ea5e82" />

It will render as entered:

<img width="708" height="281" alt="image" src="https://github.com/user-attachments/assets/eae4c250-ca7e-4917-b1a6-28822b1f236a" />


# Entering HTML as documentation

## Using CKEditor in "UI" mode (with full UI)

1. Enter the desired HTML and select the entire snippet
2. Click on the "paragraph format" dropdown
3. Select "Computer Code"

<img width="685" height="217" alt="image" src="https://github.com/user-attachments/assets/b32cffba-3d94-47fb-8659-afb22559d0d9" />

When you look behind the scenes, using the "Source" button, you can see that CKEditor wraps the HTML in `<code>` tags and encodes the HTML:
 
<img width="681" height="221" alt="image" src="https://github.com/user-attachments/assets/fbb03429-cce5-4aa6-99f6-33312575c57d" />

When the forum post is displayed, the HTML will display as readable HTML:

<img width="708" height="276" alt="image" src="https://github.com/user-attachments/assets/55c2f588-6c4a-428d-ab46-dd3a8ba9c5fb" />


## Using CKEditor in "Source" mode


When entering in the "Source" mode in CKEditor, enter HTML--but wrap the HTML in `<code>` tags:

<img width="671" height="177" alt="image" src="https://github.com/user-attachments/assets/fc63552c-ccd5-4739-a560-ebffce7411d4" />

The HTML will display as readable HTML rather than being rendered:

<img width="709" height="283" alt="image" src="https://github.com/user-attachments/assets/cf6e7fe1-3ae8-4c14-8c81-5d7e784ba5e9" />

## Using CKEditor in "UI" mode (with limited UI)


Directly enter the HTML, but wrap in `<code>` tags:

<img width="686" height="191" alt="image" src="https://github.com/user-attachments/assets/61fe17f1-f36a-4c66-8d63-45bbe81ca076" />


When the forum post is displayed, the HTML will display as readable HTML:

<img width="719" height="249" alt="image" src="https://github.com/user-attachments/assets/fbc3bbe5-53b2-40b9-bc8f-35ff606f6880" />



## Using "Quick Reply" box

1. Click the `code` icon:

<img width="717" height="253" alt="image" src="https://github.com/user-attachments/assets/ff8b9589-e4a2-4b79-9d68-9799cd37e565" />

2. This will insert `[code]` tags:

<img width="714" height="254" alt="image" src="https://github.com/user-attachments/assets/e9c4a3fb-8b69-43c4-9752-9f8310e0b6d9" />

3. Insert your HTML between the `[code]` tags:

<img width="714" height="257" alt="image" src="https://github.com/user-attachments/assets/abb9283a-f3a3-4d92-b70f-b239f1472e73" />

The resulting post will display as readable HTML:

<img width="709" height="278" alt="image" src="https://github.com/user-attachments/assets/37e675a0-6744-49f7-954d-87e54cbc1358" />


# Entering XML as documentation

## Using CKEditor in "UI" mode (with full UI)

1. Enter the desired XML and select the entire snippet
2. Click on the "paragraph format" dropdown
3. Select "Computer Code"

<img width="714" height="373" alt="image" src="https://github.com/user-attachments/assets/617d4f18-85be-4467-bd29-35ee194db9bf" />


When the forum post is displayed, the XML will display as readable XML:

<img width="714" height="454" alt="image" src="https://github.com/user-attachments/assets/53e7e8b8-0a04-429e-b9cc-5d43a842a4e2" />


## Using CKEditor in "source" mode

When entering in "Source" mode in CKEditor, enter HTML--but wrap the XML in `<code>` tags:

<img width="686" height="224" alt="image" src="https://github.com/user-attachments/assets/83226c9d-217c-4e8b-9ed6-24fbb42e3aa4" />

When the forum post is displayed, the XML will display as readable XML:

<img width="708" height="273" alt="image" src="https://github.com/user-attachments/assets/9a2a1186-ecb2-4955-9468-957fface3202" />

## Using CKEditor in "UI" mode (with limited UI)

Enter the desired XML wrapped in `<code>` tags:

<img width="681" height="267" alt="image" src="https://github.com/user-attachments/assets/792630af-541c-4f7b-89af-92adcfecac91" />

When the forum post is displayed, the XML will display as readable XML:

<img width="714" height="242" alt="image" src="https://github.com/user-attachments/assets/358f07d5-be35-4c41-b362-fcc49832fb7d" />


## Using "Quick Reply" box

1. Click the `code` icon:

<img width="715" height="247" alt="image" src="https://github.com/user-attachments/assets/2c29db98-b88b-4afc-81fd-e9ab26f3295b" />

2. This will insert `[code]` tags:

<img width="717" height="247" alt="image" src="https://github.com/user-attachments/assets/2511be0b-8e86-4044-bbc9-7932d35ba960" />


3. Insert your XML between the `[code]` tags:

<img width="691" height="323" alt="image" src="https://github.com/user-attachments/assets/442888d4-a55f-42fe-b908-cd6b8fa0b678" />

The resulting post will display as readable XML:

<img width="716" height="282" alt="image" src="https://github.com/user-attachments/assets/a58b2108-d9c2-41f1-9980-e2fb0a21ea19" />
