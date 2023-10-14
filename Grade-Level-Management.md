# Grade Level Management API Documentation

Welcome to the Grade Level Management API documentation. This guide provides an overview of the available endpoints and their functionality.

## Retrieve All Grade Levels

### GET /gradelevels

Retrieve a list of all grade levels.

**Request Type**: GET

**Response**: Returns an `Iterable` of `Gradelevel` objects representing all grade levels.

Example return:
```
{
    "id": 10,
    "gradeName": "Grade 10"
}
```

## Add a New Grade Level

### PUT /add

Add a new grade level.

**Request Type**: PUT

**Parameters**:
- `gradelevel` (Request Body): The `Gradelevel` object representing the new grade level to be added.

**Response**: Returns a `String` indicating the result of the add operation, such as "Grade level is created" or "Grade level already exists."

```
http://localhost:8080/api/v1/gradelevel/add
{
    "id": 11,
    "gradeName": "Grade 15"
}
```

## Delete a Grade Level

### DELETE /delete

Delete a grade level by providing a `Gradelevel` object.

**Request Type**: DELETE

**Parameters**:
- `gradelevel` (Request Body): The `Gradelevel` object to be deleted.

**Response**: Returns a `String` indicating the result of the delete operation, such as "Grade level was deleted" or "Grade level does not exist."

```
http://localhost:8080/api/v1/gradelevel/delete
{
    "id": 11,
    "gradeName": "Grade 11"
}

or

http://localhost:8080/api/v1/gradelevel/delete
{
    "id": 11
}
```

## Delete Grade Level by ID

### DELETE /delete/{id}

Delete a grade level by its unique ID.

**Request Type**: DELETE

**Parameters**:
- `id` (Path Variable): The ID of the grade level to be deleted.

**Response**: Returns a `String` indicating the result of the delete operation, such as "Grade level was deleted" or "Grade level does not exist."

```
http://localhost:8080/api/v1/gradelevel/delete/id/11
is equivalent to making request to with the data below:
http://localhost:8080/api/v1/gradelevel/delete
{
    "id": 11,
}
```

## Update a Grade Level

### POST /update

Update an existing grade level.

**Request Type**: POST

**Parameters**:
- `gradelevel` (Request Body): The `Gradelevel` object containing the updated grade level information.

**Response**: Returns a `String` indicating the result of the update operation, such as "Grade Level was updated" or "Grade level is empty. Fill grade_level value."

To rename the Grade name with an ID of 11 just change the data from:
```
{
    "id": 11,
    "gradeName": "Grade 11"
}
```
**TO**
```
{
    "id": 11,
    "gradeName": "Grade 12"
}
```