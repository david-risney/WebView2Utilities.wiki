You can use WebView2Utilities to create a diagnostics report that is a zip containing the same info that WebView2Utilities displays:

0. [Install and run WebView2Utilities](https://github.com/david-risney/WebView2Utilities#install--run)
1. Select the `Host Apps` tab.
2. Ensure your app is running.
3. Select your app from the list on the left.
4. Click the `Create Report` button.
5. Select a folder in which to save in the Save As dialog, and click `OK`.
6. Note that Explorer is opened with your generated report zip file selected. You can now email or otherwise distribute the file.

Note that the `Report Created` dialog warns you that the report file may contain personally identifiable information. This is the same information displayed by WebView2Utilities plus any chromium log files, crash dump files, and potentially other log files in the future. You can open the report zip and examine the files yourself.

![image](https://user-images.githubusercontent.com/2541336/217975869-10dbd669-0cc8-4de2-ab06-2fe49ed02b1a.png)

See also [How to: Generate chromium logs](https://github.com/david-risney/WebView2Utilities/wiki/How-to:-Generate-chromium-logs) for how to generate chromium logs that can be included in this report.