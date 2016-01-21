The plugin adds the JIRA button to the Ready! API toolbar. You click this button to create JIRA items directly from Ready! API. 

The entire procedure is as follows:

1. Run your test in Ready! API. You can create an item after the test is over. 

2. Make sure a test step, test case, test suite or test project is selected in the Navigator panel (it is on the left of the application window).

3. Click **JIRA** on the toolbar:
 
  ![The JIRA toolbar item](/SmartBear/ready-jira-plugin/wiki/images/click-jira-toolbar-item.png)

  The **Create a new JIRA item** dialog will appear:
 
   ![The Create JIRA Item dialog](/SmartBear/ready-jira-plugin/wiki/images/create-jira-issue-dialog.png)

  In the dialog, select your JIRA project and item type, and click **OK**.

4. Ready! API will read information about item fields from JIRA and will display the dialog, where you can specify these fields’ values:

  ![Specify JIRA item fields](/SmartBear/ready-jira-plugin/wiki/images/new-jira-bug-dialog.png)

  **Note:** the required fields have a red frame.

  Three options at the bottom of the dialog box let you attach the test log, your test project and arbitrary files to the new item:
 
  ![The 'Attaching files' options](/SmartBear/ready-jira-plugin/wiki/images/attach-files-options.png)

5.  After you specified the item fields, click **OK**. The plugin will pass the entered data to JIRA.

  If the item has been created successfully, the plugin will display a message with the item’s URL like this --
 
  ![A message with the item URL](/SmartBear/ready-jira-plugin/wiki/images/issue-created-message.png)

  Otherwise, you will see an error message.

For information on typical issues, see [**Troubleshooting**](Troubleshooting).