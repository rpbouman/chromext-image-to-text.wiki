The Image-to-Text Contexmenu extension relies on experimental features of Google Chrome. 
As a result, sometimes runtime errors occur. 
Although we're doing our best to catch and mitigate these, it is not always possible to avoid them

We list some well-known issues here just to explain their cause and if possible, suggest some troubleshooting tips

## Unexpected Error: Model crashed.
<img width="251" height="129" alt="image" src="https://github.com/user-attachments/assets/c73af9a0-fe87-48e9-a50a-92d29c7b9668" />

If this happens, you can inspect the Model Status tab of the [chrome://on-device-internals/](chrome://on-device-internals/) page. 

<img width="742" height="482" alt="image" src="https://github.com/user-attachments/assets/d21a49b2-f2cc-40be-aa4f-469c7075fe96" />

If the Model crash count exceeds the maximum, you absolutely need to Reset the crash count or else 