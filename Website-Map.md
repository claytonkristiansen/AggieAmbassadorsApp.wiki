# Aggie Ambassadors Website Map

## Public Facing Pages

### Sign-in Page 
The sign-in page prompts the user to sign in using a Google account. This is handled on the backend through the Google oAuth API. This page also redirects back to the landing page after a successful login. If the login is unsuccessful, it redirects back to the sign-in page and notifies the user the sign-in was unsuccessful.

![missing sign-in image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/signinpage.png)

### Landing Page
This is the main page that the user can use to navigate to anywhere else on the website. Here, the user can also sign out.

![missing landing image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/landingpage.png)

### Organizations Page
This is the page that shows the list of organizations. Users can go here to see what organizations are supported by Aggie Ambassadors.

![missing organizations image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/organizationspage.png)

### Organization Page
This page shows details about a specific organization. Only admins will be able to see the "Administrator Actions" section, where they can edit and delete organizations.

![missing organization image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/organizationpage.png)

### Events Page
This page shows details about a specific event. Only admins can click the "edit" button to edit the event, or "delete" to delete the event.

![missing events image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/eventspage.png)

### Account Page
This page allows users to edit their personal account details.

![missing account image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/editeventpage.png)

## Admin Facing Pages

### Show all Members Page
This admin only page displays each member in a list. Admins can click on users to view more details about the user.

![missing members image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/memberspage.png)

### Show Member Page
This admin only page displays details about a specific user. Admins can click on the "Edit account" button to edit the user.

![missing members image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/memberspage.png)

### Edit Member Page
This admin only page allows admins to edit the details of a specific user. These details modifiable by the admins are:
- Privilege level (stochastic value)
- Position level (string)

![missing edit members image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/editmemberpage.png)

### Attendance Records Page
This admin only page shows all the attendance records generated. Attendance records represent a single user that has signed up for a single event. The purpose of this page is for admins to verify that users signed up for an event on time and attended the event.

![missing attendance records image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/attendancerecordspage.png)

### Edit Attendance Record Page
This admin only page allows admins to edit the details of a specific attendance record. These details are:
- Member (string)
- Event (string)
- Confirmed attending (bool)

![missing edit attendance records image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/editadttendancerecordpage.png)

### Edit Organization Page
This page allows admins to edit the details of a specific event. These details are:
- Name (string)
- Contact name (string)
- Contact email (string)
- Contact phone (string)
- Contact title (string)

![missing edit organization image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/editorganizationpage.png)

### Edit Event Page
This page allows admins to edit the details of a specific event. These details are:
- Title (string)
- Location (stochastic value)
- Event date (date)
- Event time (time)
- Description (string)

![missing edit event image](https://github.com/claytonkristiansen/AggieAmbassadorsApp/blob/test/wikiimages/editeventpage.png)