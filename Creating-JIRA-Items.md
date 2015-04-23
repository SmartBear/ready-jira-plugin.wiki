The plugin adds the JIRA button to the Ready! API toolbar. You click this button to create JIRA items directly from Ready! API. 

The entire procedure is as follows:

1. Run your test in Ready! API.

2. After the test is over, click **JIRA** on the toolbar:
 
  ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/click-jira-toolbar-item.png)

3. The **Create a new JIRA issue** dialog will appear:
 
   ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/create-jira-issue-dialog.png)

  In the dialog:

    * Select the JIRA project to which you would like to add an item, and 
    * Choose the type of the item to create.
    * Click **OK**.

4. Ready! API will read information about the item fields and display the following dialog, where you can specify these fields’ values:

  ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/new-jira-bug-dialog.png)

  Note: Required fields have a red frame. Make sure to populate all these fields in the dialog.

  We would like to pay your attention to the three fields at the bottom of the dialog box:
 
  ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/attach-files-options.png)

  These are not item fields, but options provided by the plugin. Use them to attach the test log, current Ready! API project and arbitrary files to the JIRA item to be created.

5. After you specified the item fields, click **OK**. The plugin will pass the entered data to JIRA.

  If the item has been created successfully, the plugin will display a message with the item’s URL like this --
 
  ![](https://github.com/SmartBear/rapi-jira-plugin/wiki-images/issue-created-message.png)

  Otherwise, you will see an error message.
