The plugin adds the JIRA button to the Ready! API toolbar. You click this button to create JIRA items directly from Ready! API. 

The entire procedure is as follows:

1. Run your test in Ready! API. You can create an item after the test is over. 

2. Make sure a test step, test case, test suite or test project is selected in the Navigator panel (it is on the left of the application window).

3. Click **JIRA** on the toolbar:
 
  ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/click-jira-toolbar-item.png)

  The **Create a new JIRA issue** dialog will appear:
 
   ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/create-jira-issue-dialog.png)

  In the dialog, select your JIRA project and item type, and click **OK**.

4. Ready! API will read information about item fields from JIRA and will display the dialog, where you can specify these fields’ values:

  ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/new-jira-bug-dialog.png)

  Three options at the bottom of the dialog box let you attach the test log, your test project and arbitrary files to the new item:
 
  ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/attach-files-options.png)

5.  After you specified the item fields, click **OK**. The plugin will pass the entered data to JIRA.

  If the item has been created successfully, the plugin will display a message with the item’s URL like this --
 
  ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/issue-created-message.png)

  Otherwise, you will see an error message.

For information on possible problems, see [**Typical Issues**](Typical-Issues).