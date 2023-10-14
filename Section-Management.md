# Section Management API Documentation

This documentation provides an overview of the endpoints available for managing sections within the attendance system.

## Retrieve All Sections

### GET /sections

Retrieve all sections.

**Request Type**: GET

**Response**: Returns an `Iterable` of `Section` objects representing all sections.

## Delete Section by ID

### GET /delete/id/{id}

Delete a section by its unique ID.

**Request Type**: GET

**Parameters**:
- `id` (Path Variable): The ID of the section to be deleted.

**Response**: Returns a `String` indicating the result of the delete operation, such as "Section with ID {id} was deleted" or "Section does not exist."

## Delete Section by Section Object

### GET /delete

Delete a section by providing a `Section` object.

**Request Type**: GET

**Parameters**:
- `section` (Request Body): The `Section` object to be deleted.

**Response**: Returns a `String` indicating the result of the delete operation, such as "Section with ID {sectionId} was deleted" or "Section does not exist."

To delete a section, you must have an object of it.
```
{
  "sectionId": "FL",
  "adviser": "Sensei",
  "room": 3,
  "gradeLevel": {
    "id": 12,
    "gradeName": "Grade 12"
  },
  "sectionName": "Marie Curie"
}

and make a DELETE Request to
http://localhost:8080/api/v1/section/delete
with the data above
```

## Add a New Section

### PUT /add

Add a new section.

**Request Type**: PUT

**Parameters**:
- `section` (Request Body): The `Section` object representing the new section to be added.

**Response**: Returns a `String` indicating the result of the add operation, such as "Section is created" or "Section already exists."

```
For typescript, you need a type for GradeLevel and this applies to other endpoints as well from other managements.
{
  "sectionId": string,
  "adviser": string,
  "room": int,
  "gradeLevel": GradeLevelType,
  "sectionName": string
}
```

## Update a Section

### POST /update

Update an existing section.

**Request Type**: POST

**Parameters**:
- `section` (Request Body): The `Section` object containing the updated section information.

**Response**: Returns a `String` indicating the result of the update operation, such as "Section was updated" or "Section does not exist."  
Every update functionalities depends on the **ID**. In other words, you can also only enter data for "sectionId" to remove section.
```
{
  "sectionId": "AB",
  "adviser": string,
  "room": int,
  "gradeLevel": GradeLevelType,
  "sectionName": string
}
or
{
  "sectionId": "AB"
}
```

## Search Sections by Adviser

### GET /search/adviser/{adviser}

Search for sections by adviser's name.  
**NOTE: ADVISER NAME SHOULD BE PRECISE**

**Request Type**: GET

**Parameters**:
- `adviser` (Path Variable): The adviser's name to search for.

**Response**: Returns an `Iterable` of `Section` objects matching the adviser's name. If no sections match the adviser's name, an empty iterable is returned.

If you made a request to:  
`http://localhost:8080/api/v1/section/search/adviser/Sensei`
This will return:
```
[
    {
        "sectionId": "MC",
        "adviser": "Sensei",
        "room": 3,
        "gradeLevel": {
            "id": 12,
            "gradeName": "Grade 12"
        },
        "sectionName": "Marie Curie"
    }
]
```