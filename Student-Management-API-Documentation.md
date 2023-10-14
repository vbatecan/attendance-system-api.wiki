# Student Management API Documentation

Welcome to the Student Management API documentation. This guide provides an overview of the available endpoints and their functionality for managing student records.

## Retrieve All Students

### GET /students

Retrieve a list of all student records.

**Request Type**: GET

**Response**: Returns an `Iterable` of `Student` objects representing all students.

## Add a New Student

### PUT /add

Add a new student.

**Request Type**: PUT

**Parameters**:
- `student` (Request Body): The `Student` object representing the new student to be added.

**Response**: Returns a `String` indicating the result of the add operation, such as "Student was added" or "Student does not exist."

```
{
  "id": 101123215313,
  "firstName": "Whitney",
  "middleName": "S",
  "lastName": "Small",
  "studentGradeLevel": {
    "id": 11,
    "gradeName": "Grade 11"
  },
  "sex": "Female",
  "studentSection": {
    "sectionId": "XB",
    "adviser": "Sensei",
    "room": 1,
    "gradeLevel": {
      "id": 1,
      "gradeName": "Grade 1"
    },
    "sectionName": "Diosdado Banatao"
  },
  "guardianName": "Olivia G. Ambos ",
  "contactGuardian": 9203688358,
  "address": "#random Random St. Lawang Bato Random City",
}
```

## Delete a Student

### DELETE /delete

Delete a student by providing a `Student` object.

**Request Type**: DELETE

**Parameters**:
- `student` (Request Body): The `Student` object to be deleted.

**Response**: Returns a `String` indicating the result of the delete operation, such as "Student was deleted" or "Student does not exist."

## Delete Student by ID

### DELETE /delete/{id}

Delete a student by their unique ID.

**Request Type**: DELETE

**Parameters**:
- `id` (Path Variable): The ID of the student to be deleted.

**Response**: Returns a `String` indicating the result of the delete operation, such as "Student was deleted" or "Student does not exist."

## Search Students by Grade Level

### GET /search/gradelevel/name/{gradeName}

Search for students by their grade level's name.

**Request Type**: GET

**Parameters**:
- `gradeName` (Path Variable): The name of the grade level to search for.

**Response**: Returns an `Iterable` of `Student` objects matching the specified grade level's name. If no students match, an empty iterable is returned.

## Search Student by ID

### GET /search/id/{id}

Retrieve a student by their unique ID.

**Request Type**: GET

**Parameters**:
- `id` (Path Variable): The ID of the student to retrieve.

**Response**: Returns the `Student` object with the specified ID or `null` if the student does not exist.

## Update a Student

### POST /update

Update an existing student's information.

**Request Type**: POST

**Parameters**:
- `student` (Request Body): The `Student` object containing the updated student information.

**Response**: Returns a `String` indicating the result of the update operation, such as "Student was updated" or "Student does not exist."

---

Please note that the actual implementation details of each endpoint are not provided in this documentation. For more detailed information about each endpoint's functionality, refer to the source code and comments in the `StudentController` class.

Thank you for using the Student Management API. If you have any further questions or need assistance, please feel free to reach out.
