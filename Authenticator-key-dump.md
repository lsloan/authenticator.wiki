Based on instructions from https://d.pr/n/JBsHYZ:

## Authenticator extension for Google Chrome key dump

1. Secondary-click the extension's icon in the Chrome toolbar.
1. Select "Inspect Pop-up" in the contextual menu.
1. In the "Developer Tools - chrome-extension://bhghoamapcdpbohphigoooaddinpkbai/popup.html" window, select the "Console" tab.
1. Enter the following JavaScript code into the console:
    ```javascript
    chrome.storage.sync.get(function(s){console.log(s)});
    ```
1. The output shown in the console includes all of your keys.  Be sure to store each key secret securely.

