Below are typical causes that prevent you from adding JIRA items with the plugin:

* You misspelled the JIRA server URL, username or password in the [plugin settings](Configuring-Plugin-Settings).

  **Important:** Pay attention to the following --
 
  - To the protocol in the _JIRA server URL_ setting. JIRA SaaS uses the _http**s**://_ protocol, not _http://_. Specifying a wrong protocol will cause a 301 error when creating JIRA items.

  - To the _Username_ setting:
   
    If you use **JIRA Cloud**, you should specify the email you use to log in to JIRA here, not the JIRA username. Specifying a wrong email will not allow the plugin to connect to your JIRA instance and load information about projects and item types.

    If you use **JIRA Server**, you should specify your JIRA username here, not the email that you use to log in to JIRA in a web browser. You can check your username in your profile settings in JIRA. Specifying a wrong username will not allow the plugin to connect to your JIRA instance and load information about projects and item types.

* You do not have permissions to create items of the selected item type in the selected JIRA project. Ask your JIRA administrator for permissions.

You can also search for problems and solutions in our [Community](http://community.smartbear.com/).
