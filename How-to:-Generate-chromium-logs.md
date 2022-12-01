You can have host apps generate a chromium log file that may help diagnose issues:

0. [Install and run WebView2Utilities](https://github.com/david-risney/WebView2Utilities#install--run)
1. Select the `Overrides` tab.
2. Press the `Add New` button.
3. Select the newly added entry in the list.
4. Change the `Host app exe` textbox to be the name of the executable file of your host app. For example, `OUTLOOK.EXE`.
5. Check the `Logging` checkbox.
6. If already running, close your host app.
7. Restart your host app.
8. Select the `Host Apps` tab.
9. Select the entry of your host app process.
10. Click the `User data folder` link to open the user data folder where you can find the chromium.log file.

When the host app creates a WebView2 it should now start generating chromium log files. They should be in the host app's user data folder.

![image](https://user-images.githubusercontent.com/2541336/203620074-056eeb18-412a-459b-8a18-ed87a3479ae4.png)

![image](https://user-images.githubusercontent.com/2541336/203619947-d844c133-2b47-4967-ba42-0297304ea47a.png)
