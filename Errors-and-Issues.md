The Image-to-Text Contexmenu extension relies on experimental features of Google Chrome. 
As a result, sometimes runtime errors occur. 
Although we're doing our best to catch and mitigate these, it is not always possible to avoid them

We list some well-known issues here just to explain their cause and if possible, suggest some troubleshooting tips.
If you want to report another issue, or if you have a feature request, please [file a new Issue](https://github.com/rpbouman/chromext-image-to-text/issues/new/choose) against this repository.

## InvalidStateError: The session cannot be cloned 

<img width="253" height="128" alt="image" src="https://github.com/user-attachments/assets/a871f85a-fd34-4d99-a00a-441f4bbcab83" />

This happens when the Model crash Count exceeds the maximum.
To remedy it, navigate to the Model Status tab of the [chrome://on-device-internals/](chrome://on-device-internals/) page. 

<img width="744" height="541" alt="image" src="https://github.com/user-attachments/assets/bb54208b-973a-4567-a23e-3d47edc5031c" />

From here, click Reset. Restart the browser and try again. 

## Unexpected Error: Model crashed.
<img width="251" height="129" alt="image" src="https://github.com/user-attachments/assets/c73af9a0-fe87-48e9-a50a-92d29c7b9668" />

If this happens, you can inspect the Model Status tab of the [chrome://on-device-internals/](chrome://on-device-internals/) page. 

<img width="742" height="482" alt="image" src="https://github.com/user-attachments/assets/d21a49b2-f2cc-40be-aa4f-469c7075fe96" />

If the Model crash count exceeds the maximum, you absolutely need to Reset the crash count and restart the browser. 
See  for more instructions.