An exciting feature of the Image-to-Text Contextmenu extension is that you can create and maintain Custom Prompts to define specific image analysis tasks.

Just by way of example, here are a few things you may do with custom prompts:
- analyse diagrams and return their contents in a structured or semi-structured format like [Mermaid](https://mermaid.js.org/)
- suggest keywords or hashtags to characterize the image
- extract data in such a way that you can easily paste it into a speadsheet application

## Managing Custom Prompts with the Options Page
Custom prompts can be managed from the extension's options page. 
You can open the Options page by clicking the Jigsaw Icon, and then finding the entry for the Image-to-Text Contextmenu plugin. From there, choose "More Options", and then "Options":

<img width="326" height="495" alt="image" src="https://github.com/user-attachments/assets/7d7fb4e8-063d-4c41-91e0-e283ebca1d96" />

This will open the Options page:

From here you can
- Create custom prompts from scratch
- Maintain your existing collection of prompts
- Browse the online Prompt Library, and add them to your collection

## Online Prompt Library
To jumpstart your custom prompt collection, you can also browse the online prompt library. This is collection of prompts that are maintained and distributed from the Image-to-Text Contextmenu github project. 

Physically, the prompt library is located in the [prompts subdirectory](https://github.com/rpbouman/chromext-image-to-text/tree/dev/prompts) of repository root. But most users will find it easier to browse then from the Prompt Library tab in the extension's Options page.

### Contributing to the Online Prompt Library
If you developed a custom prompt and you'd like to share it, then feel free to [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) to this repository.

Your prompt should be a file called prompt.js which should be in its own subdirectory below [prompts](https://github.com/rpbouman/chromext-image-to-text/tree/dev/prompts). For reference, checkout the [Extract only Text](https://github.com/rpbouman/chromext-image-to-text/blob/dev/prompts/Extract%20only%20Text/prompt.json) prompt.
