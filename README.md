# Hospital Management System

**C# · ASP.NET Core · Entity Framework Core · Oracle Database · Docker · Swagger · Serilog**

This backend connects a doctor's weekly schedule to the patient visit and the records that follow it. Patients, doctors, secretaries and administrators use the same system with different access permissions.

## From appointment to follow-up

| Stage | What the system handles |
| --- | --- |
| Scheduling | Calculate open slots from weekly schedules, validate working hours and manage cancellations. |
| Consultation | Record medical notes and prescriptions against patient profiles. |
| Lab work | Store blood test, MRI and X-ray results. |
| Billing | Track payments by SGK, cash or card. |

## Architecture

The project follows Clean Architecture. The domain layer defines the core entities. The application layer handles operations such as calculating appointment availability. The persistence layer maps records to Oracle through Entity Framework Core, while the API exposes the operations through documented HTTP endpoints.

## Access and accountability

A role determines which operations a user can perform. Profile links further restrict which records a patient or doctor can access. Audit logs capture sign-ins, appointment actions and prescription activity. Serilog provides separate application logs for troubleshooting.

---

This repository is a public project overview. The implementation is maintained in a separate private repository.
