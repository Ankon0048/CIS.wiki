The system implementation can divided into two parts, web implementation and model implementation.

***

## Web Implementation 

* Initially, the frontend pages were created and then integrated into the Django framework.
* The welcome page greets users, offering options to register or log in if they already have an account.
* After logging in, the dashboard provides general information, advanced search capabilities, and notifications.
* Users can file charge sheets by entering case details and suspect descriptions via the charge sheet filing tab.
* Law enforcement officers and super-admins have separate dashboards with functionalities like criminal record insertion, assigning officers to jurisdictions, and sending notifications.

### Landing and Splash Screens

* **Splash Screen** 

|<img src="https://github.com/Ankon0048/CIS/blob/master/Splash%20screen.png" height="400px">|
|-----------|

* **Landing Screens:** A series of onboarding screens introducing the app’s purpose, features, and usability.

|<img src="https://github.com/Ankon0048/CIS/blob/master/Landing%20Screen%200.png" height="300px">|<img src="https://github.com/Ankon0048/CIS/blob/master/Landing%20Screen%202.png" height="300px">|
|-----------|-----------|

|<img src="https://github.com/Ankon0048/CIS/blob/master/Landing%20Screen%201.png" height="300px">|<img src="https://github.com/Ankon0048/CIS/blob/master/Landing%20Screen%203.png" height="300px">|
|-----------|-----------|

|<img src="https://github.com/Ankon0048/CIS/blob/master/Landing%20Screen%204.png" height="300px">|<img src="https://github.com/Ankon0048/CIS/blob/master/Landing%20Screen%205.png" height="300px">|
|-----------|-----------|

|<img src="https://github.com/Ankon0048/CIS/blob/master/Landing%20Screen%206.png" height="300px">|<img src="https://github.com/Ankon0048/CIS/blob/master/Landing%20Screen%207.png" height="300px">|
|-----------|-----------|

### User Registration and Login

* **Registration Flow:** User registers with email authentication, ensuring secure access.

|<img src="https://github.com/Ankon0048/CIS/blob/master/New%20Register%201.png" height="250px">|<img src="https://github.com/Ankon0048/CIS/blob/master/New%20Register%202.png" height="250px">|<img src="https://github.com/Ankon0048/CIS/blob/master/New%20register%20Email%20Auth.png" height="250px">|
|-----------|-----------|-----------|

* **Login Page:** Login screen for existing users.

|<img src="https://github.com/Ankon0048/CIS/blob/master/New%20Register%20Logn.png" height="400px">|
|-----------|

### User Dashboard and Case Management

* **User Home Screen:** The user dashboard provides navigation to various features, including filing cases and viewing updates.

|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20Home%20Screen.png" height="400px">|
|-----------|

* **File a Complaint:** Screens illustrating the complaint filing process with details about the incident and suspects.

|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20Case%20Complain%201.png" height="250px">|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20Case%20Complain%202.png" height="250px">|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20Case%20Complain%203.png" height="250px">|
|-----------|-----------|-----------|

* **Dashboard Update:** The dashboard is updated with the newly filed complaint. A pending status case is append to his board.

|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20Dashboard%20Updated.png" height="300px">|
|-----------|

* **Case Progress:** The user views the case status, was it accepted or rejected by authorities.

|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20seeing%20his%20case%20is%20accepted.png" height="300px">|
|-----------|

### User Suspect Identification

* **Identify Criminals:** Users identify suspects from a selection of images and update their case accordingly.

|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20choosing%20from%20varity%20of%20criminal%20who%20is%20the%20one%20that%20hijacked%20him.png" height="400px">|
|-----------|

* **Dashboard Updated:** Users select a criminal so the case status become OnGoing. It will be updated to Completed when police will take action against that criminal.

|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20Dashboard%20Updated%20as%20he%20select%20a%20criminal.png" height="400px">|
|-----------|

### User Sending Emergency Requests

* **Emergency Request Flow:** Users can submit emergency requests with a detailed message and location.

|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20Sending%20a%20Emergency%20Req%200.png" height="300px">|<img src="https://github.com/Ankon0048/CIS/blob/master/User%20Sending%20a%20Emergency%20Req%201.png" height="300px">|
|-----------|-----------|

###  Notifications and Advanced Search

* **Notifications:** The user receives real-time notifications about updates on cases and actions taken.

|<img src="https://github.com/Ankon0048/CIS/blob/master/Notification%20Panel.jpg" height="200px">|
|-----------|

* **Advanced Search:** Users can search for cases using advanced filters like victim name and case status.

|<img src="https://github.com/Ankon0048/CIS/blob/master/Advance%20Search%20with%20victim%20name%20and%20status.jpg" height="300px">|
|-----------|


###  Police Dashboard and Operations

* **Police Authentication:** Police officers log in with credentials provided by the super admin.

|<img src="https://github.com/Ankon0048/CIS/blob/master/Police%20Auth%20his%20account%20created%20by%20superadmin.png" height="250px">|
|-----------|

* **Police Dashboard:** Police dashboard showcasing case updates and status changes.
|<img src="" height="600px">|
|-----------|

* **Case Details:** Police officers view detailed case information and suspect descriptions.
|<img src="" height="600px">|
|-----------|

* **Case Actions:** Police take action on identified suspects and notify users.

|<img src="" height="600px">|
|-----------|

* **Police Advanced Search:** Police use advanced filters to search for cases by status and other criteria.

|<img src="" height="600px">|
|-----------|


###  Criminal Record Management

* **Add Criminal Records:** Officers add new criminal records to the database after apprehending suspects.

|<img src="" height="600px">|
|-----------|

* **View Criminal Records:** Officers view all criminal records, including newly added entries.

|<img src="" height="600px">|
|-----------|


###  Emergency Response

* **Responding to Emergencies:** Police receive emergency requests, locate the emergency and take immediate action.

|<img src="" height="600px">|
|-----------|

###  Super Admin Features

* **Super Admin Dashboard:** The super admin dashboard includes tools for assigning officers, managing records, and monitoring operations.

|<img src="" height="600px">|
|-----------|
















