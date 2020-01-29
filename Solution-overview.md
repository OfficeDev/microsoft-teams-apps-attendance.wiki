
Attendance app is a Power Apps application which is created using Power Automate and connectors such as OneDrive, SharePoint list, Office365Users, Office365Groups.

**Power App**

In this app, we are using 4 types of connectors - SharePoint list, Flows, Office365Groups and Office365Users.
The app package contains the manifest JSON file, Flow and Power App configuration files which also include the .msapp file.The files in the Flow folder provide the connection details for all the data sources used in the app.

**Power Automate**

Attendance app is using Power Automate platform to export student records in OneDrive. Power Automate transforms the SharePoint list data into CSV file which gets exported to the Teacher's personal OneDrive.

**Connectors**

In Attendance app, we are using the following connectors: 

- SharePoint to save and read data from a SharePoint list
- Flows to export student records CSV file in OneDrive
- Office365Groups to read group member list
- Office365Users to read user profile information

**There are two types of user roles for the underlying SharePoint site**

- App Owners: App owners will create the SharePoint list and provide appropriate access to teachers. 
- App Members: All teachers who use the app will be App members and be able to perform read/write operations on the SharePoint lists

Attendance app has two pages:

**Take Attendance**

In this page, Teachers can mark and record attendance for a class that they conducts for the current date or for a date in the past up to 30 days. Take Attendance page comprises of 3 sections:

- Input fields
- Summarized metrics for the class, date and time
- A detailed attendance view of each student who is part of the class

[[/Images/TakeAttendance.png|Take attendance page]]

**Historic Attendance**

In this page, Teachers can view a summarized historic attendance report for a class that they conduct from the current date up to 365 in the past. The page will contain consolidated metrics and student records for the selected duration. Teachers will be able to export entire class attendance records or can opt to export individual student records for the selected duration.

[[/Images/HistoricAttendance.png|Historic attendance page]]