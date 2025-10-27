An exciting feature of the Image-to-Text Contextmenu extension is that you can create and maintain Custom Prompts to define specific image analysis tasks. Once defined, they show up as items in a submenu of the Image-to-Text Contextmenu item:

<img width="427" height="488" alt="image" src="https://github.com/user-attachments/assets/46a5710e-8bbc-4a7d-b487-7ad1c440f4a3" />

To use the custom prompt, simply click on its context menu item.
### Examples
Just by way of example, here are a few things you may do with custom prompts:
- analyse diagrams and return their contents in a structured or semi-structured format like [Mermaid](https://mermaid.js.org/)
- suggest keywords or hashtags to characterize the image
- extract data in such a way that you can easily paste it into a speadsheet application

## Managing Custom Prompts with the Options Page
Custom prompts can be managed from the extension's options page. 
You can open the Options page by clicking the Jigsaw Icon, and then finding the entry for the Image-to-Text Contextmenu plugin. From there, choose "More Options", and then "Options":

<img width="326" height="495" alt="image" src="https://github.com/user-attachments/assets/7d7fb4e8-063d-4c41-91e0-e283ebca1d96" />

This will open the Options page:

<img width="844" height="436" alt="image" src="https://github.com/user-attachments/assets/bd2feb15-aefd-455a-9a2c-4d241f8fb760" />

Left of the options page is the sidebar with two tabs:
- Custom Prompts: this gives you access to your personal prompts collection.
- Prompt Library: this lists all prompts available in the online library.

### Adding a new Prompt
Activate the Custom Prompts tab in the sidebar of the options page.
In the toolbar at the top of the page, there's an Add New button. Click it.

After clicking the Add New Button, the new prompt appears in the sidebar.
The newly created prompt is automatically selected.

Whenever a prompt is selected in the sidebar, a form appears to the right side of the sidebar, 
The form can be used to define the new prompt, or edit an existing one:

<img width="844" height="436" alt="image" src="https://github.com/user-attachments/assets/8fbb85e8-e993-46cd-aa81-d00095222643" />

### Defining the prompt 
Defining the prompt requires you to fill out the form.
The form will always reflect the details of the prompt that is currently selected in the sidebar.
Right above the form, there's a toolbar for applying actions pertaining to the currently selected prompt.

#### The name
Fill out the name field. The name field is mandatory and cannot be empty.

The name you enter lets you identify your prompt within the collection. 
The name will also be used as label for the context menu to invoke the prompt on a webpage image.
For this reason you should give your prompt a unique name (although this is not enforced).

#### The prompt text
Below the name field is a textarea where you can fill out the actual prompt. 
This text will passed to the model along with the image when activating the context menu item for your custom prompt.
 
The prompt text should be a plain English language text on how to analyse the image, as well as how to generate a response.
If you need some help on writing the prompt text, check out the [Prompting Guide 101](https://workspace.google.com/resources/ai/writing-effective-prompts/).

#### The response constraint
The response constraint textarea can be used if you want the response to be a JSON document.
The JSON schema will in that case be used as a strict description of the structure of the response.

The form will validate if the entered text is valid JSON, but it will not check if it is a valid JSON Schema.

You can use the Generate JSON Schema button to draft a JSON schema. 
When using the Generate JSON Schema functionality, the prompt text will be used as instructions for generating the JSON Schema.
You can always manually tweak the JSON Schema, as well as the prompt text afterwards.

### Saving your prompt
Be sure to click the Save button after making changes in the form. 
This ensures your edits are persisted.

### Editing existing prompts
To modify an existing prompt, simply find it in the Sidebar, and then click to select it.
Selected prompts are highlighted in the Sidebar, and their details are automatically loaded into the form.

Editing is just a matter of modifying the form's fields.

To store your edits, click Save button.

### Undoing your changes
When you make some edits but want to go back to the previously stored state, click the Restore button.
This will re-populate the form with the values as they were the last time you saved the prompt.
Beware that after saving your changes, you cannot undo them anymore!

### Cloning a prompt
Sometimes, it can be useful to create a new prompt based on an existing one. 
Click Clone to create an exact copy of an existing prompt. 
After clicking Clone, the new Prompt is automatically selected so you can edit it.

### Deleting a prompt
Find the prompt in the sidebar, and select it. 
Then click the Delete button.

Beware that clicking the Delete button permanently removes the prompt. 
There is no undo action available.

## Online Prompt Library
To jumpstart your custom prompt collection, you can also browse the online prompt library. This is 
collection of prompts that are maintained and distributed from the Image-to-Text Contextmenu github project. 

Physically, the prompt library is located in the [prompts subdirectory](https://github.com/rpbouman/chromext-image-to-text/tree/dev/prompts) of repository root. But most users will find it easier to browse then from the Prompt Library tab in the extension's Options page:

<img width="844" height="436" alt="image" src="https://github.com/user-attachments/assets/ac857b0c-ff30-4853-9b60-8d215c9abaf7" />

### Browsing the Prompt Library
Activate the Prompt Library tab in the sidebar. All available prompts appear in the sidebar.

You can use the Search field in the sidebar to locate specific prompts. 
Search works by matching the search term to the name of the prompts, in a case-insensitive manner.
Just type your search term, and the sidebar will be automatically updated.

To review a particular prompt from the prompt library, simply select it.
Its details will be loaded into the form so you can review it. 

<img width="844" height="436" alt="image" src="https://github.com/user-attachments/assets/5adffe7f-b0dc-4bcf-9498-69497aa4afe4" />

Once you found a prompt that you like, you can click the Add to my Prompts button to copy it to your personal collection.
From that point on, it becomes an ordinary Custom prompt, which you can edit, save, etc. 

### Contributing to the Online Prompt Library
If you developed a custom prompt and you'd like to share it, then feel free to [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) to this repository.

Your prompt should be a file called prompt.js which should be in its own subdirectory below [prompts](https://github.com/rpbouman/chromext-image-to-text/tree/dev/prompts). For reference, checkout the [Extract only Text](https://github.com/rpbouman/chromext-image-to-text/blob/dev/prompts/Extract%20only%20Text/prompt.json) prompt.

In addition, you should also write a wiki page called ```Prompt: <your-prompt-name>```.
Refer to the wiki page for the [Extract-only-Text prompt](https://github.com/rpbouman/chromext-image-to-text/wiki/Prompt:-Extract-only-Text).
