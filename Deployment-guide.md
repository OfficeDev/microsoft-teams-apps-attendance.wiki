**Prerequisites**

To begin, you will need:
  
- Power Apps Studio
- Power Automate
- SharePoint
- Office 365
- A copy of the Attendance App GitHub repo ([https://github.com/OfficeDev/microsoft-teams](https://github.com/OfficeDev/microsoft-teams))

  
**Step 1:**  **Create SharePoint site**

1. Open Teams desktop app or open [https://teams.microsoft.com/go#](https://teams.microsoft.com/go#) 

2. Click on the **Teams** tab in the left menu bar.
3. Click on Join or create team button.

![joinorcreateteam](/Wiki/Images/joinorcreateteam.png)

4. Click on **Create team** button.

![createteam](/Wiki/Images/createteam.png)

5. A popup will open where you need to select the type of the team. Select **Staff**.

![selectteamtype](/Wiki/Images/selectteamtype.png)

6. A popup will open where you need to enter the team details such as name and descrition. Click **Next** and team will get created.

![EnterTeamInformation](/Wiki/Images/EnterTeamInformation.png)

7. A popup will open where you need to add members(teachers) in your created team. Add all the teacher and then close the popup.

![addteachersinteam](/Wiki/Images/addteachersinteam.png)

8. The team will get created successfully which will also create a SharePoint site of the same name.
9. Enter the SharePoint URL [https://<"tenant">.sharepoint.com/_layouts/15/sharepoint.aspx](https://<tenant>.sharepoint.com/_layouts/15/sharepoint.aspx) in a browser and login using your SharePoint credentials. Check here and you will be able to see the SharePoint site of the same name.

  
**Step 2: Create SharePoint List**

Create a new list in the same site you created in Step 1. Follow the steps outlined below to create and add columns to the list.

1. Click on the new option on the left side of page and select List.

  ![createnewlist](/Wiki/Images/createnewlist.png)

  
2. Enter List name as **SessionMetadata (**Name the list and column name same as given here**)**. Click on create. You will then be navigated to a page where you have to enter column names. To add columns click on add column and select data type.

  ![AddColumn](/Wiki/Images/AddColumn.png)

  
3. Add below columns under **SessionMetadata** list:

|Name of Column|Type|Comment|
|---|---|---|
|LessonId|Single line of text|Unique value for each session|
|ClassId|Single line of text|Microsoft teams unique id of class (Team)|
|LessonDate|Date|Lesson date|
|StartTime|Single line of text|Start time of lesson|
|EndTime|Single line of text|End time of lesson|
|ClassName|Single line of text|Name of class|
|TeacherEmailAlias|Single line of text|Email alias of teacher|
|StartTimeNumber|Number|Start time in number to calculate lesson duration and comparison|
|EndTimeNumber|Number|End time in number to calculate lesson duration and comparison|

  
4. After creating columns in list, go to your site by clicking on your site name.

5. Repeat 2 step again and create a new list with name **AttendanceRecord**.

6. Add below columns under **AttendanceRecord** list:

|Name Of Column|Type|Comment|
|---|---|---|
|StudentLessonUniqueId|Single line of text|Guid of each attendance taken for student|
|LessonId|Single line of text|Unique id of lesson|
|Date|Date|Lesson date|
|Attendance|Single line of text|Attendance for each student i.e. present, absent, late, excused|
|StudentEmailId|Single line of text|Email id of student|
|Notes|Single line of text|Note for each taken attendance|
|AttendanceTakenBy|Single line of text|Teacher email id who took attendance|
|ClassId|Single line of text|Class Id for which attendance is taken|
|StartTime|Single line of text|Start time of lesson for which attendance is taken|
|EndTime|Single line of text|End time of lesson for which attendance is taken|
|StudentName|Single line of text|Student name of the particular class|
|ClassName|Single line of text|Name of the class|

  

**Step 3: Run PowerShell script to create AAD group and add teachers in the group**

1. To run the PowerShell script, the user must be the admin of the Azure account, he/she must have access to create or delete group, add or remove users in the group.

2. Open the file **Create-Teachers-ADGroup.ps1** file in PowerShell Administrator mode by providing its path (Admin can download the PowerShell file inside **Scripts** of the repository).

3. Admin has to provide 3 parameters before running the PowerShell file as below:

	 - GroupName
	 - GroupNickname
	 - AccountSkuId (License for Teacher)

  

4. Please provide the parameters as given in screenshot below

5. Please provide the GroupName in double quotation marks ("Name of the group") if the name contains spaces in between.

6. Admin will be asked to login twice after he/she runs the command

	1. for connection with Azure AD.
	2. for connection with Msol Services.

  ![PowerShellScript](/Wiki/Images/powershellScript.png)

  
7. After successfull execution of PowerShell script, a group will be created in Azure Active Directory and all the teachers will get added in the group.

8. Please note down the name of the group which you have created as it will be needed further steps.

  
**Step 4: Giving Permission to SharePoint List**

1. Open your SharePoint site and click on Settings icon in the side header and then click on **Site permissions**.

![permissionsettings](/Wiki/Images/permissionsettings.png)

2. Next, click on **Advanced Permissions settings**

3. You will have three groups with different level of permissions. Open **Attendance App Members** List.

![Sitepermissions](/Wiki/Images/Sitepermissions.png)

4. Click on New and then click on Add users to this group.

![AddUsertositepermissions](/Wiki/Images/AddUsertositepermissions.png)

5. Add the group name meant for teachers in the popup and and click on Share.

![addTeacherAlias](/Wiki/Images/AddTeachersGroupImg.png)

6. Similarly add every teacher alias in **Attendance App Members** group.

  
**Step 5: Import Package in Power Apps using zip file**

1. Navigate to Power Apps. [Click here](https://make.powerapps.com)

2. Click on apps in the left side pane. Then click on import canvas App.

![clickImport](/Wiki/Images/1_importcanvasApp.png)

3. Select the package zip file you want to import.

![importpackage](/Wiki/Images/1_importZipPackage.PNG)

4. Once the app is successfully imported, you will be able to see the package details page.

  ![importdatasources](/Wiki/Images/3_PackageDetails.PNG)

5. In package details page, click on **select during import** for SharePoint connection in **import setup** column. 

  ![selectNewConnectionImport](/Wiki/Images/4_SelectDuringImport.PNG)


6. Click on **Create new** button in the popup. The page will open in a new browser tab.

  ![CreateNewDatasources_1](/Wiki/Images/5_CreateAConnection.png)


7. Click on **Create a connection** button.


8. You will be able to see the list of available connections. Click on **+** for SharePoint connection.

![addSharePointconnection](/Wiki/Images/6_ClickonPlusSign.png)


9. Check **Connect directly (Cloud services)** option in the popup and click and on **Create** button.

![PopupAfterPlusClick](/Wiki/Images/7_PopupAfterPlusClick.png)

  
10. A Sign in popup will open. Login using your tenant credentials.

![SignInCreateConnection](/Wiki/Images/8_SignInCreateConnection.png)

  
11. A new connection will be created. You should be able to see the status as Connected.

![SharepointConnected](/Wiki/Images/9_SharepointConnected.png)

12. Navigate back to the **import package** tab. Once the connection is created, you will be able to see the connection in the Import setup dialog.

13. If you are not able to see the SharePoint connection, click on **Refresh List** button in the dialog.

![ClickRefreshListButton](/Wiki/Images/10_sharepointConnectedPowerApp.PNG)

14. Click on the connection name to select it and then click on Save.

![Saveconnection](/Wiki/Images/10_sharepointConnectedPowerApp_2.PNG)

  
15. You will be able to see that SharePoint is connected to your tenant.

  ![SharepointConnectionImported](/Wiki/Images/11_SharepointImported.PNG)

  
16. Repeat the steps from #5 for One Drive for Business connection.

17. You will be able to see OneDrive and SharePoint connection imported in your tenant.

![AllConnectionsImported](/Wiki/Images/12_AllConnectionsImported.PNG)

18. Now, click on import button at the bottom of the page.

  

  
**Step 6: Edit DataSource**

Edit SharePoint DataSource.

1. Click on **Open app** link when zip package is successfully imported. You will be redirected to Power Apps portal.

![OpenPowerAppsList](/Wiki/Images/13_PackageSuccessfullyImported.PNG)

  
2. Click on **Open** menu at the left side > **Power Apps** > Attendance App which you have imported.

![OpenPowerApp](/Wiki/Images/12_OpenPowerApp.PNG)


3. The app will request your permission to use all the listed data connections.

![AllowConsentPopup](/Wiki/Images/13_AllowConsentPopup.png)

  
4. Once the app opens, in the horizontal menu, click on **View** and select **Data sources**.


5. Click on the 3 dots (Options) for SharePoint data sources **AttendanceRecord** and **SessionMetaData** and click on remove. You have to add the list which you have created in SharePoint in Step 2.

  ![RemoveSharePointDataSources](/Wiki/Images/14_RemoveSharepointDataSources.PNG)


6. Go to View menu item and select Data sources. Search for SharePoint, select it and click on Add Connection.

 ![selectSharePointdatasource](/Wiki/Images/6_selectsharepoint.png)

  
7. Enter the newly created SharePoint URL in pop-up window.

![SharePointDatasource](/Wiki/Images/SharepointDatasource_1.PNG)

  
8. Choose SessionMetaData, AttendanceRecord lists and select connect.

![chooseCreatedList](/Wiki/Images/chooseList.png)

  
Edit Flow DataSource

1. Open preview.flow.microsoft.com

2. Go to My Flows

![Editflow](/Wiki/Images/Editflow.png)

3. You can see the flows (ExportAll, ExportStudent) connected to Power Apps. Go to the flow (ExportAll) and click on edit.

4. Now change the site address to new SharePoint site which you have created in step 1.
![ChangeSiteAddress](/Wiki/Images/15_EditFlow.png)

5. Now select AttendanceRecord as List Name which you have created in step 2.

![SelectListname](/Wiki/Images/16_EditFlow_ListName.png)

6. Repeat the same step for another flow (ExportStudent).

  
**Step 7: Share Power App**

1. Admin needs to share the app to all individuals who will be using the app.

2. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

3. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

![ImportedPowerAppView](/Wiki/Images/16_ShareApp.PNG)

4. Click on 3 dots (Options) for your app and click on Share.

5. Enter the group name meant for teachers in the popup and click on Share. You can enter multiple aliases.
	![writeTeacherGroupAlias](/Wiki/Images/17_writeTeacherName.PNG)


**Step 8: Share Flow**

1. Admin needs to share all the flows as well to all the teachers who will be using the app.

2. Open [https://preview.flow.microsoft.com/en-us/](https://preview.flow.microsoft.com/en-us/)

3. Go to My Flows menu in the left menu bar and you will be able to see the flow you have imported.

  ![ImportedFlows](/Wiki/Images/ShareFlow_1.png)

4. Click on 3 dots (Options) for your flow **Export All** and click on Share.

5. Enter the teachers group name, it will show the group name in auto suggest box. Click on it.

	![EnterTeacherGroupAlias](/Wiki/Images/ShareFlow_2.png).

6. You will be prompted to provide access to all the coonections used in the flow. Click on **ok** and the flow will be shared to the teacher group.

![ClickOkbutton](/Wiki/Images/ShareFlow_3.png).

7. Repeat the same steps for **ExportStudent** flow.

  

**Step 9: Export Teams Package**

1. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

2. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

3. Click on 3 dots (Options) for your app and click on Add to Teams.

![Add to Teams](/Wiki/Images/16_ShareApp.PNG)

4. Click on Download App in the popup to download a zip package.

![DownloadTeamsPackage](/Wiki/Images/19_DownloadTeamsPackage.PNG)


**Step 10: Adding app to teams**
1. Go to Teams > Apps (in the left menu) > Upload a Custom App.

2. Select the downloaded zip package from the previous step.

![Uploadfile](/Wiki/Images/2_Uploadfile.PNG)

3. Click on Add > Add to a team in the popup.

![Addtoteams](/Wiki/Images/3_Addtoteams.PNG)

4. Select the team.

![SelectTeams](/Wiki/Images/4_SelectTeams.PNG)

5. Click on **Setup a tab**.

  ![SetUpTab](/Wiki/Images/5_SetUpTab.PNG)

  
6. The description for the app will be shown in the popup, click on Save.

  ![AddTabToTeams](/Wiki/Images/7_AddTabToTeams.PNG)

  
7. You will be able to see the app in the tab.

![PowerAppAddedToTeams](/Wiki/Images/8_AddedTab.PNG)