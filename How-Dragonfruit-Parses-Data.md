The goal of Dragonfruit is to make data accessible by parsing it into models and APIs in a predictable way and then serve those APIs.  

[ data ] -> [ parser ] -> [ server ]


# Parsing JSON
Dragonfruit translates JSON objects into Swagger models which can be accessed by API endpoints and filtered by queries.  

Dragonfruit will store your sample data as the **Example** for properties and elements in the Swagger specification.

The property names in your sample data  will become the property names in the Swagger model.  Query parameters are similarly named after the property they query.  For example, this sample data

    {
        "numField":1,
        "textField":"some text"
    }

would by queryable like this 

`http://your.api/api/resource/?numField=1&textField=some%20text` 

## Simple Data Types
### Numbers

* **Type:** Integer or Float
* **Query Parameters:** 
    * [property name]: query must exactly match the value given

If the number in the sample data is a whole number (no decimal place), the property will be an integer, otherwise it will be a float.  

**Note:** strings with numbers in them (like `"123"`) will be parsed as strings.  


# 




