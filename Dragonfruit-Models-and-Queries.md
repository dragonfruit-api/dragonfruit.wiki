# Models, Properties and Queries
Dragonfruit translates JSON objects into Swagger models which can be accessed by API endpoints and filtered by queries.  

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
**Note:** Dragonfruit parses explicit strings with numbers in it (like `"123"`) as strings.  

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
            "SampleId": {
                "title": "SampleId",
                "type": "integer"
            },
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

```json
    {
        "name": "intFieldRangeStart",
        "type": "integer"
    },
    {
        "name": "intFieldRangeEnd",
        "type": "integer"
    },
    {
        "name": "intField",
        "type": "integer"
    },
    {
        "name": "floatFieldRangeStart",
        "type": "number"
    },
    {
        "name": "floatFieldRangeEnd",
        "type": "number"
    },
    {
        "name": "floatField",
        "type": "number"
    }
```



# 




