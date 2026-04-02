
1️⃣ Introduction
The Hospital Management System is a web-based application developed to manage the day-to-day operations of a hospital efficiently. The purpose of the project is to provide a centralized digital platform where patients can register, book appointments, view medical records, and track their treatment status. The system also provides an admin panel through which hospital staff can manage patient records, doctor schedules, appointments, billing, and overall hospital workflow.
The project is built using Python, Flask, SQL Alchemy, SQLite, HTML, CSS, and Jinja2 templates. Flask is used as the backend web framework to handle routes and requests. SQL Alchemy is used as the ORM to connect the application with the SQLite database. SQLite is used to store all important project data such as patient details, doctor information, appointments, prescriptions, billing records, and feedback. The frontend is designed using HTML templates and a CSS stylesheet to create login pages, dashboards, patient profiles, appointment pages, and billing screens.
This project is useful because many hospitals still rely on manual record-keeping systems such as paper files and registers. These traditional methods often lead to data loss, delays in accessing patient information, scheduling conflicts, and lack of proper coordination between departments. This system solves those issues by storing all hospital data in one place and providing a structured workflow for both patients and hospital staff.
The basic idea of the system is that a patient registers and books an appointment, the admin or receptionist assigns the patient to the appropriate doctor, the doctor examines the patient and updates diagnosis and prescriptions, the system manages billing and records, and finally, the patient can view reports and provide feedback about the services.

2️⃣ Problem Statement
In existing hospital environments, patient records and hospital operations are often not managed through a proper digital system. Many hospitals still rely on manual processes or unstructured methods to handle patient registration, appointments, medical records, billing, and staff coordination. This can lead to delays, miscommunication, data loss, and inefficient patient care.

The major problems in the existing system are:

* No centralized database for patient records
* No proper appointment scheduling system
* Difficulty in tracking patient history and treatments
* No efficient coordination between departments (doctors, lab, pharmacy)
* No real-time updates on patient status
* No proper billing and record management system
* No feedback mechanism from patients
* No reliable record for future medical reference

A new system is needed to make hospital management faster, more accurate, and well-organized. The main problem addressed by this project is the lack of a centralized hospital management system that can store, manage, track, and update patient information, appointments, treatments, billing, and feedback efficiently.

3️⃣ Objectives:
* To provide a secure registration and login system for patients, doctors, and admin
* To allow patients to book appointments online with available doctors
* To maintain complete patient records including medical history and treatments
* To provide an admin dashboard for managing hospital operations
* To assign doctors to patients based on specialization and availability
* To track appointment status as Scheduled, In Progress, or Completed
* To manage billing, prescriptions, and medical reports efficiently
* To notify patients about appointments, updates, and reports
* To allow patients to submit feedback after treatment or consultation
* To maintain all hospital data in a secure and persistent database

The main functions of the system include patient registration, login, appointment booking, dashboard viewing, profile management, doctor management, patient record handling, billing management, report generation, notification handling, and feedback submission. The benefits of the system include reduced paperwork, improved patient care, faster service, better coordination between departments, enhanced transparency, and accurate record keeping.

4️⃣ Literature Review
Hospital Management Systems (HMS) are widely used in healthcare institutions such as hospitals, clinics, and diagnostic center’s. Similar systems include electronic health record (EHR) systems, clinic management software, patient management portals, and hospital ERP systems such as Epic Systems and Cerner. These systems are designed to manage patient information, schedule appointments, handle billing, and track medical treatments efficiently.

Most existing HMS solutions use web frameworks, relational databases, and user-friendly interfaces with dashboards for administrators, doctors, and patients. Common technologies used include Python, Java, PHP, MySQL, PostgreSQL, HTML, CSS, and JavaScript. Advanced systems also include features like appointment scheduling, electronic prescriptions, lab report integration, automated notifications, analytics, and role-based access control.

The main advantage of existing hospital management systems is that they improve efficiency, reduce paperwork, and ensure better patient care through organized data management. However, many enterprise-level HMS solutions are complex, expensive, and require significant infrastructure, making them unsuitable for small hospitals or academic projects. This project focuses on a simpler and more practical implementation using Flask and SQLite. It provides essential features such as patient registration, appointment booking, record management, billing, notifications, and feedback while remaining lightweight, cost-effective, and easy to understand.


 5️⃣ System Design – Hospital Management System (HMS):
The system is designed as a web application with a backend, database, and frontend interface. The backend is implemented using Flask. SQL Alchemy models are used to represent the database tables. HTML templates are used to render pages dynamically. Patients, doctors, and admin use the same application but see different interfaces based on their roles.
Important database entities in the system are:
•	Patient
•	Doctor
•	Appointment
•	Medical Record
•	Billing
•	Notification
•	Feedback
•	Description of Tables
Patient Table:
Stores patient information such as name, email, age, gender, contact number, address, password, and role.
Doctor Table:
Stores doctor details such as name, specialization, department, availability, contact details, and role.
Appointment Table:
Stores appointment details such as appointment ID, patient ID, doctor ID, date, time, status (Scheduled, In Progress, Completed), and remarks.
Medical Record Table:
Stores patient diagnosis, treatment details, prescriptions, test results, and visit history linked with patient and doctor IDs.
Billing Table:
Stores billing information such as bill ID, patient ID, consultation charges, test charges, total amount, and payment status.
Notification Table:
Stores messages sent to patients regarding appointments, reports, or billing updates.
Feedback Table:
Stores patient feedback after treatment or consultation is completed.

Algorithm for Patient Registration:
Start
Open registration form
Enter name and password
Save patient record in database
Show success message
Redirect to login page
Stop

Algorithm for Login:
Start
Open login form
Enter name and password
Search user in database (patient/doctor/admin)
If role is admin, open admin dashboard
If role is doctor, open doctor dashboard
If role is patient, open patient dashboard
If invalid, show error message
Stop

Algorithm for Appointment Booking:
Start
Patient logs in
Open appointment booking page
Select doctor, date, and time
Check doctor availability
If not available, show error message
If available, create appointment
Set status as Scheduled
Save appointment in database
Show success message
Redirect to dashboard
Stop

Algorithm for Doctor Update (Diagnosis & Treatment):
Start
Doctor logs in
Open assigned appointments
Select a patient
View patient details and history
Enter diagnosis and treatment details
Update medical record
Change appointment status to Completed
Save changes in database
Create notification for patient
Show success message
Stop

Algorithm for Billing Process:
Start
Admin opens billing section
Select patient
Fetch treatment and consultation details
Calculate total bill
Generate bill record
Set payment status (Paid/Unpaid)
Save bill in database
Notify patient
Show success message
Stop


Algorithm for Feedback Submission:
Start
Patient opens completed appointment
Check whether appointment belongs to logged-in patient
Check whether appointment status is Completed
Check whether feedback already exists
If allowed, enter feedback message
Save feedback in database
Show success message
Stop


Flowcharts to include in Word:
•	Main menu flowchart:
Login → Patient Dashboard / Doctor Dashboard / Admin Dashboard → Book Appointment / View Records / Update Records / Billing / Feedback / Logout
•	Registration flowchart
•	Appointment booking flowchart
•	Doctor diagnosis and update flowchart
•	Billing process flowchart
•	Feedback submission flowchart

Flowchart symbols:
•	Oval → Start and Stop
•	Rectangle → Process
•	Diamond → Decision
•	Arrow → Flow Direction
This structure keeps the Hospital Management System organized, efficient, and easy to understand while covering all essential functionalities similar to the Helpdesk Support System.
 
6️⃣ Implementation
The project is implemented in **Python using Flask**. The main implementation is stored in **app.py**. The code begins by importing required modules such as Flask, SQLAlchemy, datetime, os, and Werkzeug security helpers. The Flask application is created and configured with a secret key and SQLite database URI.

Technologies and Concepts Used:
* Flask routes
* SQLAlchemy ORM models
* Sessions for authentication
* Password hashing
* Form handling
* Database CRUD operations
* Dynamic HTML rendering using Jinja2
* CSS-based responsive UI

 Main Models Implemented in the Project:
* Patient
* Doctor
* Appointment
* MedicalRecord
* Billing
* Notification
* Feedback

Helper Functions:
check_doctor_availability()** → Checks whether the doctor is available at the selected time
calculate_bill()** → Calculates total cost based on consultation and treatment
get_appointment_status()** → Maintains consistent appointment status
get_sorted_appointments()** → Sorts appointments based on date and priority

 Important Routes Implemented in the Project:
* `/` and `/login` → Login page
* `/register` → Patient registration
* `/dashboard` → Patient dashboard
* `/doctor` → Doctor dashboard
* `/admin` → Admin dashboard
* `/book` → Appointment booking
* `/appointment/<id>` → View appointment details
* `/medical_record/<id>` → View/update medical records
* `/billing/<id>` → Billing details
* `/feedback/<id>` → Feedback submission
* `/logout` → Logout




 Important Implementation Details:
* Passwords are stored in hashed form using **generate_password_hash()**
* Passwords are verified using **check_password_hash()** during login
* Admin account is created automatically if not present
* Default doctor/specialization entries are inserted on first run
* Appointment status is standardized (Scheduled, In Progress, Completed)
* Notifications are created for appointment updates and completion
* Patients can only view their own records and appointments
* Feedback can only be given after appointment completion

Database File Used in the Project:
* `instance/hospital.db`

Observed Live Database State (Example):
Tables present: patient, doctor, appointment, medicalrecord, billing, notification, feedback
Current row counts:
* patient: 3
* doctor: 5
* appointment: 2
* medical record: 2
* billing: 2
* notification: 1
* feedback: 0

 Other Important Files Used in Implementation:
* `requirements.txt` → Project dependencies
* `templates/base.html` → Common layout
* `templates/login.html` → Login page
* `templates/register.html` → Registration page
* `templates/dashboard.html` → Patient dashboard
* `templates/doctor.html` → Doctor dashboard
* `templates/admin.html` → Admin dashboard
* `templates/book_appointment.html` → Appointment booking page
* `templates/view_appointment.html` → Appointment details page
* `templates/medical_record.html` → Medical records page
* `templates/billing.html` → Billing page
* `templates/feedback.html` → Feedback form
* `static/style.css` → UI styling

Explanation of Important Functions:
login()
Used to authenticate users (patient/doctor/admin) by checking email and password.
Stores user ID and role in session.
Redirects to respective dashboard.

 register()
Used to create a new patient account.
Checks whether the email already exists.
Stores password in hashed form.

 dashboard()
Displays patient details, upcoming appointments, notifications, and medical history.
Marks notifications as read after viewing.

doctor_dashboard()
Used by doctors to view assigned appointments and patient details.
Allows updating diagnosis and treatment records.


 admin_panel()
Used to manage doctors, patients, and appointments.
Allows viewing all records and system control.

book_appointment()
Used by patients to book appointments.
Checks doctor availability and schedules appointment.

 view_appointment()
Displays full appointment details.
Allows doctors to update status and treatment.
Creates notification when appointment is completed.

medical_record()
Stores and retrieves patient diagnosis, prescriptions, and reports.

 billing()
Generates and displays billing details.
Calculates total cost and updates payment status.

 feedback()
Collects patient feedback after appointment completion.
Prevents duplicate feedback submission.

 logout()
Clears session and logs out the user.
This implementation of the **Hospital Management System** ensures efficient handling of patient data, appointments, medical records, and billing while maintaining a simple, structured, and easy-to-understand architecture similar to the Helpdesk Support System.




7️⃣ Testing
Testing was performed to ensure that all major modules of the Hospital Management System (HMS) work correctly. The application was tested for authentication, patient registration, appointment booking, doctor updates, billing, notifications, and feedback.

Test Cases Table
Test Case: Patient Registration
Input: Valid patient details
Expected Output: Patient account created successfully
Actual Output: Correct
Test Case: Duplicate Registration
Input: Existing email
Expected Output: User already exists message
Actual Output: Correct
Test Case: Login
Input: Valid email and password
Expected Output: Redirect to appropriate dashboard (patient/doctor/admin)
Actual Output: Correct
Test Case: Invalid Login
Input: Wrong password
Expected Output: Invalid credentials message
Actual Output: Correct
Test Case: Appointment Booking
Input: Doctor, date, and time
Expected Output: Appointment created with Scheduled status
Actual Output: Correct
Test Case: Doctor Availability Check
Input: Booking at already occupied time slot
Expected Output: System shows not available message
Actual Output: Correct
Test Case: Doctor Update (Diagnosis & Treatment)
Input: Enter diagnosis and treatment details
Expected Output: Medical record updated successfully
Actual Output: Correct
Test Case: Appointment Completion
Input: Doctor marks appointment as Completed
Expected Output: Status updated and notification created
Actual Output: Correct
Test Case: Billing Generation
Input: Patient treatment details
Expected Output: Bill generated with total amount
Actual Output: Correct
Test Case: Notification Creation
Input: Appointment completed or bill generated
Expected Output: Notification sent to patient
Actual Output: Correct
Test Case: Feedback Submission
Input: Completed appointment with feedback message
Expected Output: Feedback stored successfully
Actual Output: Correct
Test Case: Duplicate Feedback
Input: Submit feedback again for same appointment
Expected Output: Feedback already submitted message
Actual Output: Correct
Input/Output Verification:
Input:
Input is collected through HTML forms on login, registration, appointment booking, medical record updates, billing, and feedback pages.
Output:
Output is displayed through rendered web pages, flash messages, appointment status indicators, billing summaries, notifications, and updated database records.

This testing confirms that the Hospital Management System functions correctly, handles edge cases properly, and ensures reliable performance across all major modules.


8️⃣ Results
The project successfully implements a complete Hospital Management System (HMS) workflow. The patient can register, log in, book appointments, and track their medical history. Doctors can view assigned appointments, update diagnosis and treatment details, and complete consultations. The administrator can manage patients, doctors, appointments, and billing. The notification system informs patients about appointment updates, and the feedback module collects patient reviews after treatment.

Results achieved in the project:
•	Successful role-based login and session management (patient/doctor/admin)
•	Automatic creation of default admin and doctor records
•	Proper database creation and storage using SQLite
•	Appointment booking with doctor availability checking
•	Appointment status tracking from Scheduled → In Progress → Completed
•	Medical record creation and update by doctors
•	Billing generation and payment status tracking
•	Notification generation after appointment updates and completion
•	Feedback submission for completed consultations
•	Separate dashboards for patient, doctor, and admin
•	Responsive and user-friendly interface for all pages

Menu options available in the system include:
•	Login
•	Register
•	Dashboard
•	Edit Profile
•	Book Appointment
•	View Appointments
•	Medical Records
•	Billing
•	Feedback
•	Doctor Dashboard
•	Admin Dashboard
•	Logout

Transaction results shown by the project include:
•	Patient registration stored in database
•	Appointment creation and scheduling
•	Doctor assignment and consultation updates
•	Medical record storage (diagnosis and prescriptions)
•	Billing generation and total calculation
•	Payment status updates
•	Notification creation for patients
•	Feedback storage after treatment

Suggested screenshots to include in the Word file:
•	Login page
•	Register page
•	Patient dashboard
•	Doctor dashboard
•	Admin dashboard
•	Appointment booking page
•	Appointment details page
•	Medical record page
•	Billing page
•	Feedback form page
•	Edit profile page
•	Database tables view (if required)

This project demonstrates a complete and structured implementation of a Hospital Management System, ensuring efficient management of patient data, appointments, treatments, and hospital operations.

9️⃣ Conclusion
The **Hospital Management System (HMS)** is a useful and practical web application for managing hospital operations in a structured and efficient way. The project successfully replaces manual record-keeping and unorganized processes with a centralized digital workflow. It demonstrates full-stack development by integrating backend logic, database management, frontend templates, and UI design into a single working system.

 The project achieved the following:
* Built a complete hospital management workflow
* Implemented authentication and role-based access (patient, doctor, admin)
* Used a persistent SQLite database for storing all hospital records
* Enabled appointment scheduling with proper status tracking
* Implemented doctor-side patient diagnosis and medical record updates
* Added billing management and payment tracking
* Enabled admin-side control over patients, doctors, and appointments
* Added notifications and feedback features

Technologies used in the project:
* Python
* Flask
* SQLAlchemy
* SQLite
* HTML
* CSS
* Jinja2
* Werkzeug Security

 Overall Benefits of the System:
* Improves hospital workflow efficiency
* Reduces manual paperwork and errors
* Provides easy access to patient records and history
* Enhances communication between patients, doctors, and admin
* Ensures better appointment management and reduced waiting time
* Maintains proper medical and billing records
* Improves transparency and patient satisfaction

This project provides a simple, effective, and scalable solution for managing hospital activities digitally while ensuring accuracy, organization, and ease of use.
🔟 Future Scope
The Hospital Management System (HMS) can be improved further in many ways. Some possible enhancements are:
Future Enhancements:
•	Add a separate login and dashboard for different hospital staff (nurses, lab technicians, pharmacists)
•	Add graphical charts and analytics on the admin dashboard (patient flow, revenue, appointment trends)
•	Connect the project with MySQL or PostgreSQL for large-scale hospital deployment
•	Implement stronger security features such as OTP login, password reset, and two-factor authentication
•	Add email and SMS notifications for appointments, reports, and billing updates
•	Add support for uploading medical reports, prescriptions, and lab test documents
•	Integrate lab management and pharmacy modules
•	Add advanced search and filtering for patient records and appointments
•	Generate reports based on date, department, doctor, and treatment type
•	Develop a mobile-friendly API or Android/iOS application for patients and doctors
•	Add support for multiple admins and role-based permissions
•	Implement online payment integration for billing
•	Enable telemedicine features such as video consultation
•	Deploy the project on a cloud server for real-world hospital usage
________________________________________
These enhancements will make the Hospital Management System more scalable, secure, and suitable for real-time healthcare environments while improving overall efficiency and user experience.

