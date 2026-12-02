# Hospital Management System

A relational database for hospital operations covering patient records, appointments, medical history, billing, staff and inventory. Built in SQL with ER-based data modelling.

Developed for the Data Modeling for Information Professionals course at the University of North Texas.

## Objective

Design a normalised schema that supports hospital administration end to end:

- Real-time access to patient data across departments
- Accurate, constraint-enforced record keeping
- Appointment scheduling that cannot create invalid bookings
- Billing tied to the services actually delivered

## Schema

Eight core entities, each with a creation script and a seeded insert script.

| Entity | Holds |
| --- | --- |
| Department | Departments and their head |
| Doctor | Doctors and department mapping |
| Nurse | Nursing staff |
| Patient | Patient records and emergency contacts |
| Insurance | Patient insurance details |
| MedicalHistory | Diagnoses and history per patient |
| Appointment | Bookings linking patient to doctor |
| BillingDetails | Service and payment records |

## Constraints and business rules

- Foreign keys across every relationship, so orphaned appointments and billing rows cannot exist
- NOT NULL on the fields the hospital cannot operate without
- A unique head per department
- A trigger on appointment dates that rejects invalid bookings

## Query work

- Filtering patient and appointment records
- Validating constraints, including rejection of invalid doctor IDs
- Department-level aggregations
- Multi-table JOINs across patient, doctor, appointment and billing
- Billing-based patient history retrieval

## Files

Sixteen SQL scripts, paired per entity as table creation and insert queries, plus:

| File | Contents |
| --- | --- |
| `Database_Creation.sql` | Database setup |
| `AppointmentDate_Check_Trigger.sql` | Date validation trigger |
| `Hospital Management System Final project(5707).pptx` | Presentation deck |

## Team

| Member | Contribution |
| --- | --- |
| Anuhya Koyyana | Coordination, documentation |
| Janhavi Kovelamudi | Database design, constraints |
| Yogesh Meka | Data insertion, ER diagram, SQL queries |
| Aaditi Bhandari | Testing, schema validation, presentation |

## Tech

SQL, Google Colab, ER diagrams, relational data modelling.

## License

Academic and demonstration purposes.
