## Prerequisites

- [Sign up](https://make.powerapps.com/?utm_source=padocs&amp;utm_medium=linkinadoc&amp;utm_campaign=referralsfromdoc) for Power Apps
- You must have a valid SharePoint Online license and permission to create lists and store data for the apps
- [Sign up](https://preview.flow.microsoft.com/en-us/) for Power Automate
- Office 365
- A copy of the Attendance app zip [package](https://github.com/OfficeDev/microsoft-teams-apps-attendance/blob/master/Package/AttendanceApp.zip)

## Step 1: Create a New Team for Staff Members

Create a Team on Microsoft Teams for staff members. Members of this team will have access to use the Attendance App (suggested team name: **Attendance** )

1. Open Teams desktop app or open [https://teams.microsoft.com/go#](https://teams.microsoft.com/go)
1. Select  **Teams**  tab in the left menu bar and click on **Join** or **create team** button.
1. Click on  **Create Team**  button.
1. Select  **Staff**  as Team type.

     [[/Images/CreateStaffTeam.png|Create staff Team]]

1. Add team name (suggested team name: **Attendance** ) and click **Next**
1. Add all staff members. It is recommended to add only staff members who have the authority to take attendance.
1. Once the Attendance Team is created successfully,  new SharePoint site with same name also gets created.

## Step 2: Convert the Microsoft Teams created for attendance into a security enabled group

If the attendance app needs to be shared with the staff members who are a part of the team created in the previous step, the Office 365 group must be converted to a security enabled group per the below steps. Once this step succeeds, any new staff member added to the Attendance Team will automatically have access to capture attendance using the app.

1. Go to [Azure Portal](https://portal.azure.com/#home) > **Manage Azure Active Directory** > **Groups** (under Manage on the left side pane) > Select the appropriate **group** > Copy the **Object Id**.

    [[/Images/ManageAADGroup.png|Manage Azure AD security group]]

1. Open Windows PowerShell (confirm you are running as an **Administrator** )

    [[/Images/PowerShellInAdmin.png|Run PowerShell in admin mode]]

1. Install the [Azure AD PowerShell module](https://docs.microsoft.com/en-us/azure/active-directory/users-groups-roles/groups-settings-v2-cmdlets)
1. Connect to Azure AD

    `Connect-AzureAD`

    [[/Images/ConnectToAzureAd.png|Manage Azure AD security group]]

1. Get the group details using the below command. In the output, ensure the **property**** SecurityEnabled **is set to** True**:

    `Get-AzureADGroup -ObjectId <ObjectID> | select *`

1. If the Security enabled is set to False, use the below command to reset the value to **True** and press **enter**

    `Set-AzureADGroup -ObjectId <ObjectID> -SecurityEnabled $True`

    [[/Images/SetAzureAdInPs.png|Set Azure AD group in PowerShell]]

## Step 3: Create SharePoint Lists

Data for the attendance app is stored in SharePoint lists. The flows in the package will create the SharePoint lists to store attendance data.

1. Open [Power Automate](https://preview.flow.microsoft.com/en-us/)
1. Ensure that the environment belongs to your tenant
 [[/Images/MyTenant.png|Check my tenant]]
  
1. Select  **My flows**  from the left navigation pane.

1. Select  **Import**  on the command bar.

1. Upload the  [CreateSharePointLists.zip](https://github.com/OfficeDev/microsoft-teams-apps-attendance/blob/master/Package/CreateSharePointLists.zip)  package from the GitHub repository.

1. Add a SharePoint connection for the new flow by selecting the  **Select during import**  link and completing the form.

   [[/Images/importpackage.png|Import Power Apps package]]

1. Select **+ Create new**

    [[/Images/CreateNew.png|Create package as New]]

1. Select **+ New Connection** on the top

    [[/Images/CreateNewConnection.png|Create new SharePoint connection]]
  
1. Select SharePoint by clicking **+**

    [[/Images/AddNewSharePoint.png|Add new SharePoint connection]]

1. Select **Connect Directly (cloud-services)** and select **Create**
    [[/Images/CreateCloudService.png|Create cloud service SharePoint connection]]
1. Enter your credentials and a new SharePoint Connection will be listed.
1. Go back to the previous tab on Automate and click on **Refresh list**.

    [[/Images/RefreshList.png|Refresh connection]]

1. Select your connection and click on **Save**.

1. Go back to the previous tab on Automate and click on **Refresh list** , select your connection and click on Save button.
1. Click Import button. Following a successful import, click Open flow.

    [[/Images/SuccessImport.png|Import package successful]]

1. Go to your Microsoft Teams – team that you created for the class, go to Files tab, click on Open in SharePoint button.

    [[/Images/GetSharePointUrlFromTeams.png|Get SharePoint Teams URL]]

1. Copy the site url from the new SharePoint site that opens up in new tab. For e.g. – “https://contoso.sharepoint.com/sites/classX”

    [[/Images/CopySharePointUrlFromBrowser.png|Get SharePoint URL from browser]]

1. Select **Run** on the top menu

   [[/Images/RunPowerApps.png|Run Power Apps]]

1. Click on Continue on the right side of the window.

    [[/Images/CreatePackageScreen.png|Continue package]]

1. On the next step , paste the Url copied in Step 19 above and click on **Run Flow**.

    [[/Images/EnterSharePointUrl.png|Enter SharePoint URL]]

1. Click on **Done**. Click refresh button to check if flow executed successfully. Once the flow is successful, the SharePoint lists should be installed.

    [[/Images/RefreshSharePoint.png|]]

1. This can be checked by navigating to the SharePoint site (Open the **Attendance** Team on Microsoft Teams > **Files** > **Open in SharePoint** ). The SharePoint lists would be added here.

    [[/Images/OpenInSharePoint.png|Open in SharePoint]]

## Step 4: Import Package in Power Apps using zip file

1. Navigate to [Power Apps](https://make.powerapps.com/).
1. Click on **Apps** in the left side pane and click on **Import canvas app**
1. Import the [**AttendanceApp.zip**](https://github.com/OfficeDev/microsoft-teams-apps-attendance/blob/master/Package/AttendanceApp.zip) zip file
1. Power App will redirect to details page.
1. In package details page, click on  **select during import**  for SharePoint connection in  **import setup**  column.

    [[/Images/SelectDuringImport.png|Select app during import]]

1. Click on  **Create new**  button in the popup. The page will open in a new browser tab.

    [[/Images/CreateNewAppConnection.png|Create new Power Apps connection]]

1. Click on  **Create a connection**  button.

1. You will be able to see the list of available connections. Click on  **+**  for SharePoint connection.

1. Check **Connect directly (Cloud services)** option in the popup and click and on  **Create**  button.
1. Login to confirm complete connection set up.
1. Navigate back to the  **import package**  tab. Once the connection is created, you will be able to see the connection in the Import setup dialog.
1. If you are not able to see the SharePoint connection, click on  **Refresh List**  button in the dialog.
1. Click on the connection name to select it and then click on Save.
1. You will be able to see that SharePoint is connected to your tenant.
1. Repeat the steps from #5 for One Drive for Business connection.
1. You will be able to see One Drive and SharePoint connection imported in your tenant.

    [[/Images/ConnectOneDriveAndSp.png|Create new Power Apps connection]]

1. Click on Import button at the bottom of the page.

## Step 5: Edit Data source

1. Click on  **Open app**  link when zip package is successfully imported. You will be redirected to Power Apps portal.

1. Click on  **Open**  menu at the left side >  **Power Apps** > Attendance App which you have imported.
1. The app will request your permission to use all the listed data connections.

    [[/Images/ConnectOneDriveAndSp.png|Connect One Drive and SharePoint permission]]

1. Once the app opens, in the horizontal menu, click on  **View**  and select  **Data sources**.
1. Search for **SharePoint** and select it.

    [[/Images/ConnectWithSharePoint.png|Connect with SharePoint from Power Apps]]

1. Enter the newly created **SharePoint URL** in pop-up window.

    [[/Images/SharePointUrl.png|Connect with SharePoint site URL flyout]]

1. Choose SessionMetadata, AttendanceRecord lists and select connect.

    [[/Images/chooseList.png|Choose list]]

1. Publish the app by selecting **Save** on the file menu (on the left edge), and then select **Publish**.

## Step 5: Edit Flow Data source

1. Open [Power Automate](https://preview.flow.microsoft.com/en-us/)

    [[/Images/Editflow.png|Edit Power Automate]]

1. Select the flows (ExportAll, ExportStudent) connected to Power Apps. Go to the flow (ExportAll) and click on edit.

    Now change the site address to new SharePoint site which you have created in step 2.

1. Now select AttendanceRecord as List Name which you have created in step 2. Save the flow

    [[/Images/GetItems.png|Get Items]]

1. Repeat the same step for another flow (ExportStudent).

## Step 6: Share Power Apps

1. Admin needs to share the app to all individuals who will be using the app.
2. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)
3. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

    [[/Images/EditPowerApps.png|Edit Power Apps]]

1. Click on 3 dots (Options) for your app and click on Share. The security enabled group created in Step 2 should be visible to add as below. **This is required to allow members to access the attendance app.**

    [[/Images/AllowMembers.png|Allow members]]

## Step 7: Adding Attendance App to Teams

1. Select the imported app, click on Add to Teams and then click on "Download App" to download the app

1. Go to the created Staff Team and click **+**. You can find detail steps for embedding Power Apps [here](https://docs.microsoft.com/en-us/powerapps/maker/canvas-apps/embed-teams-app)

    [[/Images/AddToTeam.png|Add Power Apps to Teams]]

1. Choose **Power Apps** , **Attendance App** , and click **Save**. You will be able to see the app in the tab.

    [[/Images/TabInTeams.png|App pinned in Teams tab]]

1. [Optional] Teams Adminstrators can sideload the application for entire organization by uploading the zip package in Teams -> Apps (in the left menu) -> Upload a Custom App.