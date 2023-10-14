# Attendance Management API Documentation

This documentation provides an overview of the endpoints available for managing student attendance.

## Retrieve All Attendance Records

### GET /attendances

Retrieve all attendance records.

**Request Type**: GET

**Response**: Returns an `Iterable` of `Attendance` objects representing all attendance records.

## Add Attendance for a Student

### POST /add/{student_lrn}

Add attendance for a student.

**Request Type**: POST

**Parameters**:
- `student_lrn` (Path Variable): The Learner Reference Number (LRN) of the student.

**Response**: No data is returned. This endpoint adds attendance for the specified student.

```
{
    "id": 108631110018,
    "firstName": "HELLO ME",
    "middleName": "M.",
    "lastName": "AHHH",
    "studentGradeLevel": {
        "id": 11,
        "gradeName": "Grade 11"
    },
    "sex": "Female",
    "studentSection": {
        "sectionId": "BX",
        "adviser": "Sensei",
        "room": 1,
        "gradeLevel": {
            "id": 11,
            "gradeName": "Grade 11"
        },
        "sectionName": "Diosdado Banatao"
    },
    "guardianName": "ERWIN",
    "contactGuardian": 639140591232,
    "address": "RANDOMPLACE RANDOMLOCATION VALENZUELA CITY"
}
```

## Update Attendance for a Student

### POST /update

Update attendance for a student.

**Request Type**: POST

**Parameters**:
- `attendance` (Request Body): The `Attendance` object containing the updated attendance information.

**Response**: Returns a `String` indicating the result of the update operation.

An example:
```
{
    "id": 102375115215,
    "firstName": "Student name",
    "middleName": "S",
    "lastName": "Ambos",
    "studentGradeLevel": {
        "id": 1,
        "gradeName": "Grade 1"{
    "id": 1,
    "date": "2023-10-12T16:00:00.000+00:00",
    "time": "7:37:23",
    "attendance_status": "LATE"
}
    },
    "sex": "Male",
    "studentSection": {
        "sectionId": "AA",
        "adviser": "Marietta",
        "room": 1,
        "gradeLevel": {
            "id": 1,
            "gradeName": "Grade 1"
        },
        "sectionName": "Diosdado Banatao"
    },
    "guardianName": "Imogene Price",
    "contactGuardian": 9343338128,
    "address": "Makalat St. Novaliches Bayan Novaliches City",
    "attendances": [
        {
            "id": 1,
            "date": "2023-10-12T16:00:00.000+00:00",
            "time": "7:37:23",
            "attendance_status": "LATE"
        }
    ]
}
```

## Delete Attendance for a Student

### DELETE /delete/{attendanceId}

Delete attendance for a student.

**Request Type**: DELETE

**Parameters**:
- `attendanceId` (Path Variable): The ID of the attendance to be deleted.

**Response**: Returns a `String` indicating the result of the delete operation.
An example:
`http://localhost:8080/api/v1/attendance/delete/id/1`
```
and this data will be deleted.
{
    "id": 1,
    "date": "2023-10-12T16:00:00.000+00:00",
    "time": "7:37:23",
    "attendance_status": "LATE"
}
```
**This attendance came from the data of Update example above, it will delete that attendance**