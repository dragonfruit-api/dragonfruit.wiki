The goal of Dragonfruit is to make data accessible by parsing it into models and APIs in a predictable way and then serve those APIs.  

[ data ] -> [ parser ] -> [ server ]

This allows you to take data that looks like this:

    {
        "fruitId":1234,
        "fruitType":"dragonfruit",
        "fruitColor":"red"
    }

and turn it into API endpoints you can query like this:

`http://your.site/api/fruits?fruitType=dragonfruit&fruitColor=red`

# Endpoints
Dragonfruit's API endpoints follow the pattern of `/type/{id}/subtype/{sub_id}/subtype2/{subtype2_id}...`.  The root type and endpoint route is specified when the command line is run, while subtypes are named after the field in the sample data they come from.  

For any given type of data, Dragonfruit will create a "collection" endpoint ending in a slash (`/type/`, `/type/{id}/subtype/`) for querying multiple items and creating new ones and a "single" endpoint (`/type/{id}`, `/type/{id}/subtype/{sub_id}`) for loading and manipulating single items.

That sounds confusing so here's an example:

**sample_data.json:**


    {
        "id":123,
        "branch":[
             "branchId":123
        ]
    }

**Command:**

`dragonfruit -type=tree -file=sample_data.json`

**Endpoints:**

    /trees/
    /trees/{id}
    /trees/{id}/branches/
    /trees/{id}/branches/{branchId}

By convention, Dragonfruit pluralizes route names.

# Operations on Endpoints
Dragonfruit uses HTTP verbs to distinguish the type of operation done on an endpoint.  Dragonfruit uses the following semantics for operations on endpoints:
* **GET** - retrieve objects
* **POST** - add a single new object
* **PUT** - replace/overwrite an existing object in its entirety
* **PATCH** - partially replace an existing object
* **DELETE** - delete an object

Dragonfruit creates standard operations for each endpoint.  For "collection" endpoints (endpoints ending in a slash) Dragonfruit will create GET and POST operations.  For "individual" endpoints, Dragonfruit will create GET, PUT, PATCH and DELETE operations.  So, for the endpoints above:

| Endpoint                        | Operations                 |
| --------------------------------| -------------------------- |
| /trees/                         | GET, POST                  |
| /trees/{id}                     | GET, PUT, PATCH and DELETE |
| /trees/{id}/branches/           | GET, POST                  |
| /trees/{id}/branches/{branchId} | GET, PUT, PATCH and DELETE |

# Querying with GET
Any "collection" endpoint (ones not ending with an `{id}` parameter) are queryable using GET parameters. Typically any simple (non array) property can be queried (see [Models and Queries](https://github.com/ideo/dragonfruit/wiki/Dragonfruit-Models-and-Queries) for the specific queries you can do based on the sample data).  

Queries are logical ANDs - only results which match all query parameters will be returned.  
For example `http://your.site/api/fruits?fruitType=dragonfruit&fruitColor=red` would return only fruits which have the type of "dragonfruit" and the color "red."

# Creating New Entities with POST
New items can be added with POSTs to the appropriate collection API. 

`http://your.site/api/fruits`
