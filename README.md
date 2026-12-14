# LINQ — LmsTrainingLab in-memory console (.NET 10)

Pure **C#** console app (no EF, no SQL, no other tech). The **LmsTrainingLab** LMS schema is modeled as classes and filled with a large deterministic seeder so you can practice **LINQ** queries.

## Run

```bash
dotnet run --project LmsLinq
```

## Query surface (`LmsDb`)

| Property | Entity |
|---|---|
| `StudentList` | `StudentProfile` |
| `InstructorList` | `InstructorProfile` |
| `UserList` | `User` |
| `CourseList` | `Course` |
| `AssessmentsList` | `Assessment` |
| `EnrollmentList` | `Enrollment` |
| `SectionList` | `Section` |
| `AssessmentAttemptList` | `AssessmentAttempt` |
| `AttendanceRecordList` | `AttendanceRecord` |
| `InvoiceList` / `PaymentList` | finance |
| … | every LMS table has a `*List` |

Create the DB with:

```csharp
var db = LmsDb.CreateSeeded(seed: 42);
```

## Layout

- `Models/Entities.cs` — all table POCOs
- `Data/LmsDb.cs` — queryable lists
- `Data/LmsSeeder.cs` — lots of related rows
- `Program.cs` — sample LINQ demos

## Org

Published under **SimulationEG** for Simulation Academy LINQ labs.
