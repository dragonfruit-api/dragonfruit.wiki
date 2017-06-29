# Models, Properties and Queries
Dragonfruit translates JSON data into Swagger models which can be accessed by API endpoints and filtered by queries.  

Dragonfruit will store your sample data as the **Example** for properties and elements in the Swagger specification.

The property names in your sample data  will become the property names in the Swagger model.  Query parameters are similarly named after the property they query.  For example, this sample data
```json
    {
        "numField": 1,
        "textField": "some text"
    }
```
would by queryable like this 

`http://your.api/api/resource/?numField=1&textField=some%20text` 

Here's a quick summary of how Dragonfruit translates JSON data to datapoints in your model and into queries:

| JSON Data Type | Example        | Model Type | Model Format | Queries |
| -------------  | -------------- | ---------- | ------------ | ------- |
| Number         | 123            | Integer    | -            | [fieldName]<br>[fieldName]RangeStart<br>[fieldName]RangeEnd |
| Number         | 123.23         | Float      | -            | [fieldName]<br>[fieldName]RangeStart<br>[fieldName]RangeEnd |
| String         | hello          | String     | -            | [fieldName] |
| String         | em@example.com | String     | email        | [fieldName] |
| String         | d6b7dde2-&#8203;0f82-&#8203;4f85-&#8203;b906-&#8203;42704813ff16 | String     | UUID         | [fieldName] |
| String         | 2017-05-19&#8203;T16:59:25Z | String     | DateTime | [fieldName]<br>[fieldName]RangeStart<br>[fieldName]RangeEnd |
| String         | 2017-05-19 | String     | Date | [fieldName]<br>[fieldName]RangeStart<br>[fieldName]RangeEnd |

## Simple Data Types
### Integers and Floats

If the number in the sample data is a whole number (no decimal place), the property will be an integer, otherwise it will be a float.  
**Note:** Dragonfruit parses explicit strings with numbers in them (like `"123"`) as strings.  

In addition to creating a parameter to query the numerical field directly, Dragonfruit will create "range" queries to allow you to set upper and lower bounds on the results returned.  
* **Type:** Integer or Float
* **Query Parameters:** 
    * **[property name]:** return records in which the field exactly matches the value in the query
    * **[property name]RangeStart:** Return records greater than the value in the query
    * **[property name]RangeEnd:** Return records less than the value in the query

#### Example
This sample data:
```json
    {
        "intField": 1,
        "floatField": 1.1
    }
```
Would return this Swagger model: 
```json
    "Sample": {
        "properties": {
            "floatField": {
                "type": "number",
                "example": 1.1
            },
            "intField": {
                "type": "integer",
                "example": 1
            }
        }
    }
```
With these queries:

| Query Field | Type | Returns |
|-------------|------|---------|
|intFieldRangeStart|integer| Items which have intFields greater than or equal to the query value|
|intFieldRangeEnd|integer|Items which have intFields less than or equal to the the query value|
|intField|integer|Items which have intFields equal to the query value |
|floatFieldRangeStart|integer| Items which have floatFields greater than or equal to the query value|
|floatFieldRangeEnd|integer|Items which have floatFields less than or equal to the the query value|
|floatField|integer|Items which have floatFields equal to the query value |

### Strings 
Dragonfruit will translate strings in your sample data into string fields in its model. All string fields are able to be queried directly.  Dragonfruit will detect strings which are UUIDs, email addresses, dates and datetime, and add the format, additional validation rules, and in some cases additional queries.  

Strings:
* **Type:** String
* **Query Parameters:** 
    * **[property name]:** return records in which the field exactly matches the value in the query

#### Example
This sample data:
```json
    {
        "stringField": "hello"
    }
```
Would return this Swagger model: 
```json
    "Sample": {
        "properties": {
            "stringField": {
                "type": "string",
                "example": "hello"
            }
        }
    }
```
With these queries:

| Query Field | Type | Returns |
|-------------|------|---------|
|stringField|string|Items which have stringFields equal to the query value |

Emails:
* **Type:** Email Address
* **Query Parameters:** 
    * **[property name]:** return records in which the field exactly matches the value in the query
* **Validation Rule:** The string must match the regular expression `(?i)[A-Z0-9._%+-]+@[A-Z0-9.-]+\\.[A-Z]{2,4}`
* **Format Label:** email

#### Example
This sample data:
```json
    {
        "emailField": "me@example.com"
    }
```
Would return this Swagger model: 
```json
    "Sample": {
        "properties": {
            "emailField": {
                "type": "string",
                "format": "email",
                "example": "me@example.com"
            }
        }
    }
```
With these queries:

| Query Field | Type | Returns |
|-------------|------|---------|
|emailField|string|Items which have emailFields equal to the query value |

UUID:
* **Type:** UUID
* **Query Parameters:** 
    * **[property name]:** return records in which the field exactly matches the value in the query
* **Validation Rule:** The string must match the regular expression `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}`
* **Format Label:** uuid

#### Example
This sample data:
```json
    {
        "uuidField": "fc47c0d1-713d-4ee5-8af0-a593a2b35a12"
    }
```
Would return this Swagger model: 
```json
    "Sample": {
        "properties": {
            "uuidField": {
                "type": "string",
                "format": "uuid",
                "example": "fc47c0d1-713d-4ee5-8af0-a593a2b35a12"
            }
        }
    }
```
With these queries:

| Query Field | Type | Returns |
|-------------|------|---------|
|emailField|string|Items which have emailFields equal to the query value |

Date Time:
* **Type:** Date Time
* **Query Parameters:** 
    * **[property name]:** Return records in which the field exactly matches the value in the query
    * **[property name]RangeStart:** Return records from after the value in the query
    * **[property name]RangeEnd:** Return records from before the value in the query
* **Validation Rule:** The string must be parsable as an RFC 3339 date/time string with the format `YYYY`-`MM`-`DD`T`HH`:`MM`:`SS`Z
* **Format Label:** date-time

Date:
* **Type:** Date
* **Query Parameters:** 
    * **[property name]:** Return records in which the field exactly matches the value in the query
    * **[property name]RangeStart:** Return records from after the value in the query
    * **[property name]RangeEnd:** Return records from before the value in the query
* **Validation Rule:** The string must be parsable as a date string with the format `YYYY`-`MM`-`DD`
* **Format Label:** date

#### Example
This sample data:

Queries:
```json
{
    "name": "emailField",
    "type": "string",
    "format": "email"
},
{
    "name": "dateField",
    "type": "string",
    "format": "date"
},
{
    "name": "dateFieldRangeStart",
    "type": "string",
    "format": "date"
},
{
    "name": "dateFieldRangeEnd",
    "type": "string",
     "format": "date"
},
{
    "name": "dateTimeField",
    "type": "string",
    "format": "date-time"
},
{
"name": "dateTimeFieldRangeStart",
"in": "query",
"type": "string",
"format": "date-time"
},
{
"name": "dateTimeFieldRangeEnd",
"in": "query",
"type": "string",
"format": "date-time"
},
{
"name": "idRangeStart",
"in": "query",
"type": "integer"
},
{
"name": "idRangeEnd",
"in": "query",
"type": "integer"
},
{
"name": "stringField",
"type": "string"
},
{
"name": "uuidField",
"type": "string",
"format": "uuid"
}
```