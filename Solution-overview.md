## Solution overview

Attendance App is created using Power Apps platform which leverages services such as Power Apps and Power Automate and connectors such as OneDrive, SharePoint list, Office365Users, Office365Groups.

**Power App**

Attendance app is a Power App which is designed and implemented using Power App platform. In Power App, we are using 3 types of connector. SharePoint list, Flows and Office365Groups and Office365Users 
Power App package contains the manifest json file. Package also have Flow and Power App configuration files which also contains .msapp file.
Flow folder contains few Json files which provide the connection details for all the data transfer needs to be happened in the app.

**Power Automate**

Attendance app is using Power Automate platform through which teacher can export the details of a particular student as well as all students in an excel file which will get created in OneDrive.

**Connectors**

Power Apps has connections to various Microsoft-based and third-party applications, including Microsoft SQL Server, SharePoint and [OneDrive](https://searchenterprisedesktop.techtarget.com/definition/Microsoft-Office-365-suite) in the Office 365 productivity suite.
In Attendance App, we are using: 

- SharePoint list to store and fetch attendance data.
- Flows to export the attendance Excel sheet in OneDrive.
- Office365Groups and Office365Users to fetch all the members in a group and their profile information.

**There are three types of access for SharePoint site**

1. App Owners: As Admin will create the SharePoint list and provide the list access to teachers, he/she should have SharePoint site owner's access. 
2. App Members: Teachers will be app members, who will be able to perform write/read operation such as initiate attendance, view attendance etc. to the SharePoint lists.
3. App Visitors: App visitors will have only read operation permission. We don't have any user in Attendance App having app visitor's access.

Attendance App has two pages:

**Take Attendance**

Teacher can mark attendance for a class that he/she conducts for today or until 30 days in the past. Take Attendance page comprises of 3 sections:

- Input fields
- Summarized metrics for the class conducted for the selected course, date and time
- A detailed attendance view of each student who is part of the course

![TakeAttendance](/Wiki/Images/TakeAttendance.PNG)

**Historic Attendance**

View a summarized attendance report for a class that he/she conducts for a period of 1 year. User can look at the historic attendance records by clicking on Historic Attendance menu item. This page will have “**Export Details**” button at the top which will export all the attendance data for the selected class and date duration. The exported csv file will be visible to the teacher in his/her OneDrive for Business.

![TakeAttendance](/Wiki/Images/HistoricAttendance.PNG)