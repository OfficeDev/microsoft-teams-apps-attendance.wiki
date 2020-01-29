## Data Stores

The app uses the following data stores:

**SharePoint List**

Attendance app leverages SharePoint list to store attendance records. Below are the 2 SharePoint lists used in the app:

**SessionMetadata**

SessionMetadata list stores the metadata of class and lesson information.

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


**AttendanceRecord**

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


**Office365Users**

Office365Users is the Office 365 connector which signed in user's following information: 

- Email id: Email id of signed in user
- Name: Display name of user 
- Jobtitle: Job title of signed in user (typically Teacher, Student, Principal)

**Office365Groups**

Office365Groups is the Office 365 connector which provides Office 365 group information for signed in user: 

- Group members: List of all members in Office 365 group (Team). 
- Owner: List of owners in Office 365 group (Team)

