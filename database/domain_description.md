# LazarCore Hospital Management System (LHMS)

## 1. Purpose

The purpose of LazarCore Hospital Management System (LHMS) is to provide a centralized platform for managing patient information, appointments, medical records, hospital staff, and administrative operations.

The system aims to improve efficiency, reduce human error, maintain accurate healthcare information, and ensure that sensitive medical data is securely managed according to user roles and permissions.

---

# 2. Domain Description

## Background

LazarCore Hospital is a medium-sized regional hospital serving approximately 120,000 residents. The hospital provides emergency care, outpatient clinics, specialist consultations, inpatient care, and follow-up treatments.

The hospital currently manages much of its patient information using spreadsheets and paper forms. This has led to duplicate patient records, scheduling conflicts, missing information, and difficulties tracking treatments.

To improve efficiency and patient safety, the hospital has decided to develop a centralized Hospital Management System (HMS).

The system will be used by receptionists, nurses, doctors, clerks, and administrators.

The goal of the system is to maintain accurate patient records, manage appointments, record medical information, and ensure that hospital staff only have access to information appropriate to their roles.

---

# 3. Functional Requirements

## 3.1 User Management

The hospital employs different categories of staff.

Every employee has:

- employee number
- first name
- last name
- email
- phone number
- employment date
- job title

Each employee belongs to one role.

Possible roles include:

- Administrator
- Doctor
- Nurse
- Receptionist
- Medical Clerk

Each employee has exactly one login account.

Each login account consists of:

- username
- hashed password
- account status

Only active accounts may log in.

---

## 3.2 Departments

The hospital is organized into several departments, including:

- Emergency
- Cardiology
- Neurology
- Pediatrics
- Orthopedics

Each department:

- has a unique name
- has a location
- is managed by one employee who serves as the department manager

Doctors and nurses belong to exactly one department.

Receptionists and clerks are not assigned to departments.

---

## 3.3 Patient Management

Each patient has:

- patient ID
- national identification number
- first name
- last name
- date of birth
- gender
- phone number
- email
- address
- emergency contact
- registration date

A patient may visit the hospital multiple times.

A patient cannot have duplicate patient records.

---

## 3.4 Appointment Management

Patients may request appointments, which are scheduled by receptionists.

Each appointment:

- belongs to one patient
- is assigned to one doctor
- has a date and time
- has a duration
- has a reason for visit
- has a status

Possible appointment statuses:

- Scheduled
- Checked In
- Completed
- Cancelled
- No Show

A doctor may have many appointments.

A patient may have many appointments.

Two appointments assigned to the same doctor may not overlap.

---

## 3.5 Patient Check-In

When arriving at the hospital, the receptionist checks the patient in.

The system stores:

- arrival time
- receptionist responsible for check-in
- appointment

Patients without appointments may also be registered as walk-in patients.

---

## 3.6 Medical Records

After examining a patient, the doctor creates a medical record.

A medical record contains:

- diagnosis
- symptoms
- examination notes
- treatment plan
- follow-up recommendations
- creation date

Each medical record belongs to:

- one patient
- one doctor
- one appointment

A patient may have many medical records.

Medical records cannot be deleted.

Only doctors may create medical records.

---

## 3.7 Vital Signs

Before the doctor examines the patient, a nurse records vital signs.

Vital signs include:

- temperature
- blood pressure
- pulse
- respiratory rate
- oxygen saturation
- weight
- height

Each vital-sign record:

- belongs to one appointment
- is recorded by one nurse

An appointment may have zero or one vital-sign record.

---

## 3.8 Prescription Management

Doctors may prescribe medications.

Each prescription contains:

- medication name
- dosage
- frequency
- duration
- instructions

A prescription:

- belongs to one patient
- is prescribed by one doctor
- is linked to one medical record

A medical record may contain multiple prescriptions.

---

## 3.9 Room Management

The hospital contains rooms.

Each room:

- has a room number
- belongs to one department
- has a room type

Examples:

- Consultation Room
- Ward
- Intensive Care Unit
- Operating Room

Appointments may optionally be assigned to a room.

---

## 3.10 Hospital Admissions

Some patients require hospital admission.

Each admission:

- belongs to one patient
- has an admission date
- has an expected discharge date
- has an actual discharge date
- has an assigned room

Patients may be admitted multiple times.

A patient may only have one active admission at a time.

---

## 3.11 Audit Logging

Every important system action is recorded.

Examples:

- User login
- Patient created
- Appointment cancelled
- Medical record created
- Prescription added

Each audit log entry stores:

- timestamp
- user responsible for the action
- action performed
- affected record

Audit logs cannot be modified.

---

# 4. Authorization Rules

## Receptionist

Can:

- create patients
- update patient contact information
- create appointments
- cancel appointments
- check patients in

Cannot:

- edit diagnoses
- prescribe medication
- access audit logs

---

## Nurse

Can:

- view patient information
- record vital signs
- update nursing notes

Cannot:

- create diagnoses
- prescribe medication
- delete patient records

---

## Doctor

Can:

- view patient information
- create medical records
- prescribe medication
- complete appointments

Cannot:

- delete patient records
- create employee accounts

---

## Clerk

Can:

- update administrative information
- register admissions
- manage discharge information

Cannot:

- access diagnoses
- prescribe medication

---

## Administrator

Can perform all actions in the system.

---

# 5. Business Rules

- Every patient has exactly one unique patient ID.
- National identification numbers must be unique.
- Every employee has exactly one user account.
- Usernames must be unique.
- Employee email addresses must be unique.
- Every doctor belongs to exactly one department.
- Every nurse belongs to exactly one department.
- A patient may have many appointments.
- A doctor may have many appointments.
- An appointment belongs to exactly one patient.
- An appointment belongs to exactly one doctor.
- Appointments cannot be scheduled in the past.
- Two appointments for the same doctor cannot overlap.
- An appointment may have at most one vital-sign record.
- A medical record belongs to exactly one appointment.
- A medical record may have many prescriptions.
- Every prescription must reference an existing medical record.
- Patients cannot have two active admissions simultaneously.
- Discharge dates cannot occur before admission dates.
- Room numbers must be unique within the hospital.
- Medical records cannot be deleted.
- Completed appointments cannot be modified except by administrators.
- Passwords are never stored in plain text.
- Only active employees may access the system.
- Every important system action must be logged.

---

# 6. Non-Functional Requirements

The system shall:

- authenticate users securely.
- store passwords using secure salted hashing.
- enforce role-based access control.
- maintain data integrity through database constraints.
- support concurrent access by multiple hospital employees.
- maintain audit logs for important operations.
- provide a REST API for client applications.
- use PostgreSQL as the primary database.
- support deployment using Docker.

---

# 7. Assumptions

- Every patient has one unique national identification number.
- Every employee belongs to exactly one role.
- Doctors and nurses work in exactly one department.
- Each appointment is assigned to one doctor.
- Only authenticated employees may access the system.
- The first version of the system supports one hospital location only.

---

# 8. Definitions

## Patient

An individual receiving healthcare services from LazarCore Hospital.

## Employee

A member of the hospital staff who performs administrative or medical duties.

## Appointment

A scheduled interaction between a patient and a doctor.

## Medical Record

A document containing information about a patient's examination, diagnosis, and treatment.

## Admission

A patient's stay in the hospital requiring assignment to a room.

## Role

A permission category defining what actions a user may perform in the system.

---

# 9. Future Scope

The first version of LazarCore Hospital Management System does not include:

- Laboratory management
- Radiology and medical imaging
- Billing and insurance processing
- Pharmacy inventory management
- Patient online portal
- SMS and email appointment reminders
- Operating theatre scheduling
- Staff payroll management
- Inventory management
- Multi-hospital support
