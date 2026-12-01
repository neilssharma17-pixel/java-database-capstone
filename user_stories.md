\# Smart Clinic Management System — User Stories



\## User Story Template



\*\*Title:\*\*



\_As a \[user role], I want \[feature/goal], so that \[reason].\_



\*\*Acceptance Criteria:\*\*

1\. \[Criteria 1]

2\. \[Criteria 2]

3\. \[Criteria 3]



\*\*Priority:\*\* \[High/Medium/Low]



\*\*Story Points:\*\* \[Estimated Effort in Points]



\*\*Notes:\*\*

\- \[Additional information or edge cases]



\---



\# Exercise 2: Admin User Stories



\## 1. Admin - Secure Login



\*\*Title:\*\*



As an admin, I want to log into the portal using my username and password, so that I can securely manage the platform.



\*\*Acceptance Criteria:\*\*

1\. The admin can enter a username and password.

2\. Valid credentials allow access to the admin dashboard.

3\. Invalid credentials display an appropriate error message.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 3



\*\*Notes:\*\*

\- Authentication should prevent unauthorized access to administrative features.



\---



\## 2. Admin - Secure Logout



\*\*Title:\*\*



As an admin, I want to log out of the portal, so that I can protect system access when I finish using the application.



\*\*Acceptance Criteria:\*\*

1\. A logout option is available to authenticated admins.

2\. Selecting logout terminates the active session.

3\. Accessing protected pages after logout requires authentication.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 2



\*\*Notes:\*\*

\- Session information should be cleared securely.



\---



\## 3. Admin - Add Doctors



\*\*Title:\*\*



As an admin, I want to add doctors to the portal, so that new healthcare providers can become available to patients.



\*\*Acceptance Criteria:\*\*

1\. The admin can enter a doctor's name, specialization, and contact information.

2\. The system validates all required fields.

3\. Successfully added doctors appear in the doctor directory.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 5



\*\*Notes:\*\*

\- Doctor information should be stored in MySQL.



\---



\## 4. Admin - Delete Doctor Profiles



\*\*Title:\*\*



As an admin, I want to delete a doctor's profile from the portal, so that outdated or inactive doctor accounts can be removed.



\*\*Acceptance Criteria:\*\*

1\. The admin can select a doctor profile for deletion.

2\. The system requests confirmation before deleting the profile.

3\. The selected profile is removed or deactivated according to the application's data-retention rules.



\*\*Priority:\*\* Medium



\*\*Story Points:\*\* 5



\*\*Notes:\*\*

\- Existing appointments should be considered before deleting a doctor's profile.



\---



\## 5. Admin - Monthly Appointment Statistics



\*\*Title:\*\*



As an admin, I want to run a MySQL stored procedure that calculates the number of appointments per month, so that I can track clinic usage statistics.



\*\*Acceptance Criteria:\*\*

1\. A MySQL stored procedure calculates appointment totals grouped by month.

2\. The procedure returns the number of appointments for each month.

3\. The results can be reviewed through the MySQL CLI.



\*\*Priority:\*\* Medium



\*\*Story Points:\*\* 5



\*\*Notes:\*\*

\- Use appointment records stored in MySQL.



\---



\# Exercise 3: Patient User Stories



\## 6. Patient - Browse Doctors



\*\*Title:\*\*



As a patient, I want to view a list of doctors without logging in, so that I can explore available healthcare providers before registering.



\*\*Acceptance Criteria:\*\*

1\. The doctor directory is publicly accessible.

2\. Patients can view doctor names and specializations.

3\. Doctor information is displayed without requiring authentication.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 3



\*\*Notes:\*\*

\- Only publicly appropriate doctor information should be displayed.



\---



\## 7. Patient - Registration



\*\*Title:\*\*



As a patient, I want to sign up using my email and password, so that I can create an account and book appointments.



\*\*Acceptance Criteria:\*\*

1\. Patients can enter an email address and password.

2\. The system validates the registration information.

3\. Successful registration creates a patient account.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 5



\*\*Notes:\*\*

\- Email addresses should be unique.

\- Passwords should be securely stored.



\---



\## 8. Patient - Login



\*\*Title:\*\*



As a patient, I want to log into the portal, so that I can manage my bookings and access my account.



\*\*Acceptance Criteria:\*\*

1\. Patients can enter their registered email and password.

2\. Valid credentials grant access to the patient dashboard.

3\. Invalid credentials display an appropriate error message.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 3



\*\*Notes:\*\*

\- Only authenticated patients should access their personal information.



\---



\## 9. Patient - Logout



\*\*Title:\*\*



As a patient, I want to log out of the portal, so that I can secure my account and protect my personal information.



\*\*Acceptance Criteria:\*\*

1\. Authenticated patients can select the logout option.

2\. Logging out terminates the active session.

3\. Protected pages require authentication after logout.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 2



\*\*Notes:\*\*

\- Session information should be cleared securely.



\---



\## 10. Patient - Book an Appointment



\*\*Title:\*\*



As a patient, I want to log into the portal and book an hour-long appointment with a doctor, so that I can receive medical consultation.



\*\*Acceptance Criteria:\*\*

1\. Patients must be authenticated before booking.

2\. Patients can select a doctor and an available appointment slot.

3\. Appointments have a duration of one hour and cannot overlap with an existing booking.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 8



\*\*Notes:\*\*

\- The system should verify doctor availability before confirming an appointment.



\---



\## 11. Patient - View Upcoming Appointments



\*\*Title:\*\*



As a patient, I want to view my upcoming appointments, so that I can prepare for my scheduled consultations.



\*\*Acceptance Criteria:\*\*

1\. Authenticated patients can access their upcoming appointments.

2\. Appointment information includes the doctor, date, and time.

3\. Only appointments belonging to the logged-in patient are displayed.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 3



\*\*Notes:\*\*

\- Appointment information should remain private.



\---



\# Exercise 4: Doctor User Stories



\## 12. Doctor - Login



\*\*Title:\*\*



As a doctor, I want to log into the portal, so that I can manage my appointments and access my dashboard.



\*\*Acceptance Criteria:\*\*

1\. Doctors can enter their registered credentials.

2\. Valid credentials grant access to the doctor dashboard.

3\. Invalid credentials display an appropriate error message.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 3



\*\*Notes:\*\*

\- Only authorized doctors should access the dashboard.



\---



\## 13. Doctor - Logout



\*\*Title:\*\*



As a doctor, I want to log out of the portal, so that I can protect my account and patient information.



\*\*Acceptance Criteria:\*\*

1\. Doctors can select the logout option.

2\. Logging out terminates the active session.

3\. Protected pages require authentication after logout.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 2



\*\*Notes:\*\*

\- Session information should be cleared securely.



\---



\## 14. Doctor - View Appointment Calendar



\*\*Title:\*\*



As a doctor, I want to view my appointment calendar, so that I can stay organized and manage my schedule.



\*\*Acceptance Criteria:\*\*

1\. Doctors can view their scheduled appointments.

2\. Appointments display the date, time, and relevant booking information.

3\. The calendar displays appointments associated with the logged-in doctor.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 5



\*\*Notes:\*\*

\- Appointment information should be displayed chronologically.



\---



\## 15. Doctor - Manage Availability



\*\*Title:\*\*



As a doctor, I want to mark my unavailability, so that patients can only book appointments during my available time slots.



\*\*Acceptance Criteria:\*\*

1\. Doctors can mark specific dates and times as unavailable.

2\. Unavailable time slots cannot be selected by patients.

3\. Changes to availability are reflected in the appointment booking system.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 5



\*\*Notes:\*\*

\- Existing appointments should be considered before changing availability.



\---



\## 16. Doctor - Update Profile



\*\*Title:\*\*



As a doctor, I want to update my profile with my specialization and contact information, so that patients have accurate and current information.



\*\*Acceptance Criteria:\*\*

1\. Doctors can update their specialization and contact details.

2\. The system validates the submitted information.

3\. Updated information is saved and reflected in the doctor profile.



\*\*Priority:\*\* Medium



\*\*Story Points:\*\* 3



\*\*Notes:\*\*

\- Only authorized doctors should modify their own profiles.



\---



\## 17. Doctor - View Patient Details



\*\*Title:\*\*



As a doctor, I want to view patient details for my upcoming appointments, so that I can prepare for scheduled consultations.



\*\*Acceptance Criteria:\*\*

1\. Doctors can view patient details associated with their upcoming appointments.

2\. Relevant patient information is displayed.

3\. Doctors cannot access patient records unrelated to their authorized appointments.



\*\*Priority:\*\* High



\*\*Story Points:\*\* 5



\*\*Notes:\*\*

\- Patient information must be protected and accessible only to authorized doctors.



\---



\# Summary



| User Role | Number of User Stories |

|---|---:|

| Admin | 5 |

| Patient | 6 |

| Doctor | 6 |

| \*\*Total\*\* | \*\*17\*\* |

