Many apps will block the end user from opening DevTools. As a developer you can use WebView2Utilities to auto open DevTools when a WebView2 is created.

0. [Install and run WebView2Utilities](https://github.com/david-risney/WebView2Utilities#install--run)
1. Select the `Overrides` tab.
2. Press the `Add New` button.
3. Select the newly added entry in the list.
4. Change the `Host app exe` textbox to be the name of the executable file of your host app. For example, `OUTLOOK.EXE`.
5. Check the `Auto open DevTools` checkbox.
6. If already running, close your host app.
7. Restart your host app.

When the host app creates a WebView2 it should now automatically open DevTools.

![image](https://user-images.githubusercontent.com/2541336/203618589-bd2c9fb0-079f-4a35-b8ae-9e76f9c1fb0f.png)

You can manually do the same thing without using WebView2Utilities by setting an appropriate registry key `[{Root}]\Software\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments` (as described [in the WebView2 docs](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/webview2-idl?view=webview2-1.0.1462.37)) to include the `--auto-open-devtools-for-tabs` command line argument.