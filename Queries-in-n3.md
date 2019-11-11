n3 is a tool that assembles data from disparate sources and allows it to be queried in a single unifying GraphQL interface. This documents the queries that n3 makes available across that data.

# Endpoint

In the default installation of n3, the endpoint for GraphQL queries is `http://localhost:1323/n3/graphql`, and authorisation is done using the HTTP header 

````
{ "Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJkZW1vIiwiY25hbWUiOiJteVNjaG9vbCIsInVuYW1lIjoibjNEZW1vIn0.VTD8C6pwbkQ32u-vvuHnxq3xijdwNTd54JAyt1iLF3I" }
````
 
# Schemas

n3 dynamically formulates schemas of the data it receives as it receives each object, and it updates those schemas as it receives more data. If you access the GraphQL endpoint of n3 and view the Schemas exposed by n3, you will see a different type for each JSON object and each XML object ingested by n3, as well as schemas for each nested container in those objects. For example, an ingest of the following SIF-AU StudentPersonal object 

````
{
        "StudentPersonal":
        {
            "RefId": "82656FA0-17B6-42BF-9915-487360FDF361",
            "LocalId": "nwkoe858",
            "PersonInfo":
            {
                "Name":
                {
                    "Type": "LGL",
                    "FamilyName": "Bailey",
                    "GivenName": "Jacquelin"
                },
                "Demographics":
                {
                    "IndigenousStatus": "3",
                    "Sex": "2",
                    "BirthDate": "2004-06-02"
                },
                "EmailList":
                {
                    "Email": [
                    {
                        "Type": "01",
                        "value": "jacquelin5@spambob.com"
                    }]
                }
            }
        }
    }
````

will generate the following types and add them to the GraphQL schema: StudentPersonal, PersonInfo, Demographics, EmailList, Email, Name. If a StudentPersonal object is loaded with more fields, the schema will be updated to reflect the new content. (In fact, it will update the GraphQL schema, as it ingests the new objects.) That means that n3 does not need to know what the schemas of ingested objects are, to enable queries on them.

Currently the schemas are not namespaced. If the same tag or attribute value is used in two different schemas, with different content, n3 will treat them as a union, and will allow the attribute values of either tag in its schema. So for example, if a completely different JSON object contains:

````
        "NewObject":
        {
            "Name": {
                "nomen": "Fred" 
            }
        }
````

the definition in the schema of the Name type is updated to:

````
type Name {
  GivenName: String
  FamilyName: String
  Type: String
  nomen: String
}
````