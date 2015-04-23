The plugin adds the JIRA button to the Ready! API toolbar. You click this button to create JIRA items directly from Ready! API. 

The entire procedure is as follows:

1.	Run your test in Ready! API.

2.	After the test is over, click **JIRA** on the toolbar:
 
3.	The **Create a new JIRA issue** dialog will appear:
 
  In the dialog:

    * Select the JIRA project to which you would like to add an item, and 
    * Choose the type of the item to create.
    * Click **OK**.

4. Ready! API will read information about the item fields and display the following dialog, where you can specify these fields’ values:

  Note: Required fields have a red frame. Make sure to populate all these fields in the dialog.

  We would like to pay your attention to the three fields at the bottom of the dialog box:
 
  These are not item fields, but options provided by the plugin. Use them to attach the test log, current Ready! API project and arbitrary files to the JIRA item to be created.

5. After you specified the item fields, click **OK**. The plugin will pass the entered data to JIRA.

If the item has been created successfully, the plugin will display a message with the item’s URL like this --
 
Otherwise, you will see an error message.
