**Prerequisites**

To begin, you will need:
  
- Power Apps Studio
- Power Automate
- SharePoint
- Office 365
- A copy of the Attendance app zip [package](https://github.com/OfficeDev/microsoft-teams-apps-attendance/blob/master/Package/AttendanceApp/AttendanceApp.zip)

## Step 1: Create New Team

Please ignore this step if you already have a Team of staff members. You can continue with Step 2 to create SharePoint lists associated with Team.  

1. Open Teams desktop app or open [https://teams.microsoft.com/go#](https://teams.microsoft.com/go#) 
2. Click on the **Teams** tab in the left menu bar.
3. Click on Join or create team button.
4. Click on **Create team** button.
5. We recommend to select **Staff** as Team type. 
6. Add team details and hit **Next**.
[[/Images/EnterTeamInformation.PNG|EnterTeamInformation]]
7. Add all staff members. It is recommended to add only staff members who has authority to take attendance. 
8. Once Team created successfully and a new SharePoint site with same name also gets created.
9. Enter the SharePoint URL [https://<"tenant">.sharepoint.com/_layouts/15/sharepoint.aspx](https://<tenant>.sharepoint.com/_layouts/15/sharepoint.aspx) in a browser and login using your SharePoint credentials. Check here and you will be able to see the SharePoint site of the same name.

## Step 2: Create SharePoint List

Navigate to SharePoint site and follow below steps to add new SharePoint list: 

1. Click on the new option on the left side of page and select List.
  [[/Images/createnewlist.png|createnewlist]]
 
2. Add List name as **SessionMetaData (**Please use the name of the list and column name same as given here**)** and click on create. 
  
3. Add below columns under **SessionMetaData** list:

|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|No need to create this column as it will be provided by default in SharePoint list. Unique value for each session|
|ClassId|Single line of text|Microsoft Teams Team id of class|
|LessonDate|Date|Lesson date|
|StartTime|Single line of text|Start time of lesson|
|EndTime|Single line of text|End time of lesson|
|ClassName|Single line of text|Name of class|
|TeacherEmailAlias|Single line of text|Email alias of teacher|
|StartTimeNumber|Number|Start time in number to calculate lesson duration and comparison|
|EndTimeNumber|Number|End time in number to calculate lesson duration and comparison|

  [[/Images/AddColumn.png|AddColumn]]
  
5. Repeat the steps to create a new list with name **AttendanceRecord**.

6. Add below columns under **AttendanceRecord** list:

|Name Of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|No need to create this column as it will be provided by default in SharePoint list. Unique id of each attendance taken for student|
|LessonId|Single line of text|Unique id of lesson|
|LessonDate|Date|Lesson date|
|Attendance|Single line of text|Attendance for each student i.e. Present, Absent, Late or Excused|
|StudentEmailId|Single line of text|Email id of student|
|Notes|Single line of text|Note for each taken attendance|
|AttendanceTakenBy|Single line of text|Teacher email id who took attendance|
|ClassId|Single line of text|Microsoft Teams Team id of class|
|StartTime|Single line of text|Start time of lesson|
|EndTime|Single line of text|End time of lesson|
|StudentName|Single line of text|Student name of the particular class|
|ClassName|Single line of text|Name of the class|

## Step 3: Create Azure Active Directory security group of teachers

Please note that this is an optional step and if you wish to add teachers manually in SharePoint then continue with step 4. This will ease the trouble of adding teachers manually and uses Office license to differentiate staff members vs students. 

1. To run the PowerShell script, the user must be the admin of the Azure account to create or delete group, add or remove users in the group.

2. Open the file [Create-Teachers-ADGroup.ps1](https://raw.githubusercontent.com/OfficeDev/microsoft-teams-apps-attendance/master/Script/Create-Teachers-ADGroup.ps1) file in PowerShell Administrator mode by providing its path (admin can download the PowerShell script inside **Scripts** of the repository).

3. Admin has to provide 3 parameters before running the PowerShell file as below:
	 - GroupName 
	 - GroupNickname
	 - AccountSkuId (if you do not know the SKU id then please check https://docs.microsoft.com/en-us/powershell/module/msonline/get-msolaccountsku?view=azureadps-1.0). It will be something like 'M365EDU266848:M365EDU_A5_FACULTY'

4. Execute the script 

`>  .\Create-Teachers-ADGroup.ps1 -groupName "Attendance staff" -groupNickName "AttedanceStaff" -accountSkuId "M365EDUXXXXX:M365EDU_A5_FACULTY"`

_TIP : Please provide the GroupName in double quotes if the name contains spaces._

5. Take a note of the group name as it will be needed further steps.

## Step 4: Giving Permission to SharePoint List

1. In SharePoint site and click on Settings icon in the side header and then click on **Site permissions**.
2. Next, click on **Advanced Permissions settings**
3. You will have three groups with different level of permissions. Open **Attendance App Members** List.
4. Click on New and then click on Add users to this group.
5. Add the group name meant for teachers in the popup and and click on Share.

[[/Images/AddTeachersGroupImg.PNG|addTeacherAlias]]

## Step 5: Import Package in Power Apps using zip file

1. Navigate to Power Apps. [Click here](https://make.powerapps.com)
2. Click on Apps in the left side pane and click on Import canvas app
3. Import the [package](https://github.com/OfficeDev/microsoft-teams-apps-attendance/blob/master/Package/AttendanceApp/AttendanceApp.zip) zip file 
4. Power App will redirect to details page.
5. In package details page, click on **select during import** for SharePoint connection in **import setup** column. 

  [[/Images/4_SelectDuringImport.PNG|selectNewConnectionImport]]

6. Click on **Create new** button in the popup. The page will open in a new browser tab.

  [[/Images/5_CreateAConnection.PNG|CreateNewDatasources_1]]

7. Click on **Create a connection** button.
8. You will be able to see the list of available connections. Click on **+** for SharePoint connection.
9. Check **Connect directly (Cloud services)** option in the popup and click and on **Create** button.
10. Login to confirm complete connection set up.
11. Navigate back to the **import package** tab. Once the connection is created, you will be able to see the connection in the Import setup dialog.
12. If you are not able to see the SharePoint connection, click on **Refresh List** button in the dialog.
13. Click on the connection name to select it and then click on Save.
14. You will be able to see that SharePoint is connected to your tenant.
15. Repeat the steps from #5 for One Drive for Business connection.
16. You will be able to see One Drive and SharePoint connection imported in your tenant.

[[/Images/12_AllConnectionsImported.PNG|AllConnectionsImported]]

17. Click on Import button at the bottom of the page.
  
## Step 6: Edit Data source

1. Click on **Open app** link when zip package is successfully imported. You will be redirected to Power Apps portal.

[[|Images/13_PackageSuccessfullyImported.PNG|OpenPowerAppsList]]
  
2. Click on **Open** menu at the left side > **Power Apps** > Attendance App which you have imported.
3. The app will request your permission to use all the listed data connections.

[[Images/13_AllowConsentPopup.PNG|AllowConsentPopup]]
  
4. Once the app opens, in the horizontal menu, click on **View** and select **Data sources**.
5. Search for SharePoint and select it.

 [[/Images/6_selectsharepoint.png|select SharePoint Data source]]
 
6. Enter the newly created SharePoint URL in pop-up window.

[[/Images/SharepointDatasource_1.png|SharePointDatasource]]

7. Choose SessionMetadata, AttendanceRecord lists and select connect.

[[/Images/chooseList.png|chooseCreatedList]]
  
*Edit Flow Data source*

1. Open https://preview.flow.microsoft.com
2. Go to My Flows

[[/Images/Editflow.png|Editflow]]

3. Select the flows (ExportAll, ExportStudent) connected to Power Apps. Go to the flow (ExportAll) and click on edit.

4. Now change the site address to new SharePoint site which you have created in step 1.
[[/Images/15_EditFlow.PNG|ChangeSiteAddress]]

5. Now select AttendanceRecord as List Name which you have created in step 2.
6. Repeat the same step for another flow (ExportStudent).
  
## Step 7: Share Power App

1. Admin needs to share the app to all individuals who will be using the app.

2. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

3. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

[[/Images/16_ShareApp.PNG|ImportedPowerAppView]]

4. Click on 3 dots (Options) for your app and click on Share.

5. Enter the group name meant for teachers in the popup and click on Share. You can also add additional members if needed. This is required to allow members to access Attendance app. 

## Step 8: Share Flow

1. Admin needs to share all the flows as well to all the teachers who will be using the app.

2. Open [https://preview.flow.microsoft.com/en-us/](https://preview.flow.microsoft.com/en-us/)

3. Go to My Flows menu in the left menu bar and you will be able to see the flow you have imported.

  [[/Images/ShareFlow_1.PNG|ImportedFlows]]

4. Click on 3 dots (Options) for your flow **Export All** and click on Share.

5. Enter the teachers group name, it will show the group name in auto suggest box. Click on it.

  [[/Images/ShareFlow_2.PNG|EnterTeacherGroupAlias]]

6. You will be prompted to provide access to all the connections used in the flow. Click on **Ok** and the flow will be shared to the teacher group.

7. Repeat the same steps for **ExportStudent** flow.
 

## Step 9: Export Teams Package

1. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

2. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

3. Click on 3 dots (Options) for your app and click on Add to Teams.

[[/Images/16_ShareApp.PNG|Add to Teams]]

4. Click on Download App in the popup to download a zip package.

## Step 10: Adding app to teams
1. Go to Teams > Apps (in the left menu) > Upload a Custom App.
2. Select the downloaded zip package from the previous step.
3. Click on Add > Add to a team in the popup.
4. Select the Staff team created in Step 1.
5. Click on **Setup a tab**.

 [[/Images/5_SetUpTab.png|SetUpTab]]
 
6. The description for the app will be shown in the popup, click on Save. 
7. You will be able to see the app in the tab.
[[/Images/8_AddedTab.png|PowerAppAddedToTeams]]