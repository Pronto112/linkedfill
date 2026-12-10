# LinkedFill

LinkedFill is a browser extension for Chrome and Comet. It fills job application forms from your CV and your saved answers. You check the form and you click Submit yourself.

LinkedFill is an independent product. It is not related to LinkedIn Corporation.

## What you need

- Chrome, Comet or another Chromium browser.
- An Anthropic API key. Get it at console.anthropic.com. You pay Anthropic for your own use.

## Install

1. Download `linkedfill-0.9.2.zip` from the latest release on the Releases page.
2. Unzip the file. You get the folder `linkedfill-0.9.2`.
3. Open `chrome://extensions` and turn on Developer mode.
4. Click "Load unpacked" and select the folder `linkedfill-0.9.2`.

The welcome page opens. Add your API key and your CV there.

## How to use

1. Open a job application form.
2. Click the LinkedFill icon. The side panel opens.
3. Click "Fill form".
4. Check the colors in the form:
   - green: the value comes from your CV or your saved answers.
   - yellow: check this value.
   - red: a new question, write your answer.
   - gray: you fill this field yourself (consents, files, personal questions).
5. Correct the fields, then click Submit yourself.

## Your data

Your CV, answers and API key stay in your browser storage. The extension sends text to Anthropic only with your key, to fill a form or write a cover letter. LinkedFill has no server.

## Update

Download the new zip, replace the old folder, and click the reload icon on the extension card in `chrome://extensions`.
