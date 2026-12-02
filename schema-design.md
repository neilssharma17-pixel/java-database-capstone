# Smart Clinic Management System — Schema Design

## MySQL Database Design

MySQL will store the clinic's structured and relational data. This includes patient accounts, doctor profiles, administrator accounts, appointments, and doctor availability.

The tables will use primary keys and foreign keys to maintain relationships and data integrity.

### Table: patients

Stores patient account and contact information.

- `id`: INT, Primary Key, Auto Increment
- `first_name`: VARCHAR(100), Not Null
- `last_name`: VARCHAR(100), Not Null
- `email`: VARCHAR(255), Not Null, Unique
- `password`: VARCHAR(255), Not Null
- `phone`: VARCHAR(20), Not Null
- `date_of_birth`: DATE, Nullable
- `address`: VARCHAR(255), Nullable
- `created_at`: TIMESTAMP, Default Current Timestamp
- `updated_at`: TIMESTAMP, Default Current Timestamp, On Update Current Timestamp

**Constraints and considerations:**
- Email addresses must be unique.
- Passwords must be securely hashed before storage.
- Patient records should generally be retained even if an account is deactivated to preserve appointment history.

### Table: doctors

Stores doctor profiles and professional information.

- `id`: INT, Primary Key, Auto Increment
- `first_name`: VARCHAR(100), Not Null
- `last_name`: VARCHAR(100), Not Null
- `email`: VARCHAR(255), Not Null, Unique
- `password`: VARCHAR(255), Not Null
- `phone`: VARCHAR(20), Not Null
- `specialization`: VARCHAR(150), Not Null
- `license_number`: VARCHAR(100), Not Null, Unique
- `created_at`: TIMESTAMP, Default Current Timestamp
- `updated_at`: TIMESTAMP, Default Current Timestamp, On Update Current Timestamp

**Constraints and considerations:**
- Each doctor must have a unique email and license number.
- Doctor passwords must be securely hashed.
- Doctor profiles should be deactivated rather than permanently deleted when appointment history needs to be retained.

### Table: admin

Stores administrator login information.

- `id`: INT, Primary Key, Auto Increment
- `username`: VARCHAR(100), Not Null, Unique
- `email`: VARCHAR(255), Not Null, Unique
- `password`: VARCHAR(255), Not Null
- `created_at`: TIMESTAMP, Default Current Timestamp

**Constraints and considerations:**
- Each administrator must have a unique username and email.
- Passwords must be securely hashed.
- Administrative access should be restricted to authorized users.

### Table: appointments

Stores appointment bookings between patients and doctors.

- `id`: INT, Primary Key, Auto Increment
- `patient_id`: INT, Foreign Key → patients(id), Not Null
- `doctor_id`: INT, Foreign Key → doctors(id), Not Null
- `appointment_time`: DATETIME, Not Null
- `duration_minutes`: INT, Not Null, Default 60
- `status`: VARCHAR(20), Not Null, Default 'Scheduled'
- `reason`: TEXT, Nullable
- `created_at`: TIMESTAMP, Default Current Timestamp
- `updated_at`: TIMESTAMP, Default Current Timestamp, On Update Current Timestamp

**Constraints and considerations:**
- Each appointment must be associated with an existing patient and doctor.
- Appointment duration defaults to 60 minutes.
- Appointment statuses can include Scheduled, Completed, and Cancelled.
- A doctor should not have overlapping appointments.
- The application should check doctor availability before confirming a booking.
- Patient and doctor records should not be permanently deleted when they have appointment history. Foreign key restrictions or account deactivation should preserve historical records.

### Table: doctor_availability

Stores the working hours and unavailable time periods for doctors.

- `id`: INT, Primary Key, Auto Increment
- `doctor_id`: INT, Foreign Key → doctors(id), Not Null
- `available_date`: DATE, Not Null
- `start_time`: TIME, Not Null
- `end_time`: TIME, Not Null
- `is_available`: BOOLEAN, Not Null, Default TRUE
- `created_at`: TIMESTAMP, Default Current Timestamp

**Constraints and considerations:**
- Each availability record belongs to a doctor.
- The end time must be later than the start time.
- The system should prevent appointments outside available hours.
- Existing appointments must be checked before availability is changed.

### Table Relationships

- One patient can have multiple appointments.
- One doctor can have multiple appointments.
- One doctor can have multiple availability records.
- Each appointment belongs to one patient and one doctor.
- Administrator accounts manage the system but do not need a direct relationship with appointments.

---

## MongoDB Collection Design

MongoDB will store flexible, document-based information that may contain nested structures and fields that can vary between records.

The prescriptions collection will complement the MySQL database by storing prescription details associated with patients, doctors, and appointments.

### Collection: prescriptions

Example MongoDB document:

```json
{
  "_id": "64abc123456789abcdef1234",
  "patientId": 101,
  "doctorId": 205,
  "appointmentId": 51,
  "prescriptionDate": "2026-12-01T10:30:00Z",
  "medications": [
    {
      "name": "Paracetamol",
      "dosage": "500mg",
      "frequency": "Every 6 hours",
      "duration": "5 days",
      "instructions": "Take with water after meals",
      "refills": 2
    },
    {
      "name": "Ibuprofen",
      "dosage": "200mg",
      "frequency": "Twice daily",
      "duration": "3 days",
      "instructions": "Take with food",
      "refills": 0
    }
  ],
  "doctorNotes": "Patient should monitor symptoms and schedule a follow-up if necessary.",
  "pharmacy": {
    "name": "Community Pharmacy",
    "location": "Main Street"
  },
  "status": "Active",
  "tags": [
    "follow-up",
    "medication"
  ],
  "metadata": {
    "createdBy": "doctor",
    "lastUpdated": "2026-12-01T10:30:00Z",
    "version": 1
  }
}
```

**Design considerations:**

- The `patientId`, `doctorId`, and `appointmentId` fields reference records stored in MySQL.
- Full patient and doctor objects are not embedded in the prescription document to avoid duplicating relational data.
- The `medications` array allows multiple medications to be stored in one prescription.
- The `pharmacy` object stores nested pharmacy information.
- Doctor notes and metadata provide flexibility for additional information.
- MongoDB allows new fields to be added as prescription requirements evolve.
- The application should validate references to MySQL records before creating prescriptions.

### Why Use MongoDB for Prescriptions?

Prescriptions may contain different numbers of medications, instructions, notes, pharmacy details, and additional metadata. MongoDB supports these flexible document structures without requiring changes to a fixed relational table whenever new prescription fields are introduced.

MySQL will remain the primary source for patient, doctor, and appointment records, while MongoDB will store the additional prescription information.

---

## Database Design Summary

| Database | Tables / Collections | Purpose |
|---|---|---|
| MySQL | patients | Patient accounts and contact information |
| MySQL | doctors | Doctor profiles and specializations |
| MySQL | admin | Administrator accounts |
| MySQL | appointments | Patient and doctor appointment bookings |
| MySQL | doctor_availability | Doctor working hours and availability |
| MongoDB | prescriptions | Flexible prescription documents and medication details |

This design separates structured relational information from flexible document-based information. It provides a foundation for implementing the Smart Clinic Management System using Spring Boot, MySQL, MongoDB, JPA, and REST APIs.