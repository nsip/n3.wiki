n3 is a tool that assembles data from disparate sources and allows it to be queried in a single unifying GraphQL interface. This documents the queries that n3 makes available across that data.

# Endpoint

In the default installation of n3, the endpoint for GraphQL queries is `http://localhost:1323/n3/graphql`, and authorisation is done using the HTTP header 

````
{ "Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJkZW1vIiwiY25hbWUiOiJteVNjaG9vbCIsInVuYW1lIjoibjNEZW1vIn0.VTD8C6pwbkQ32u-vvuHnxq3xijdwNTd54JAyt1iLF3I" }
````
 
# Schemas

## Ingested Objects

n3 dynamically formulates schemas of the data it receives as it receives each object, and it updates those schemas as it receives more data. If you access the GraphQL endpoint of n3 and view the Schemas exposed by n3, you will see a different type for each JSON object and each XML object ingested by n3, as well as schemas for each nested container in those objects. 

TODO: Is the schema specific to a context, or does it range over every object ingested in the node?

For example, an ingest of the following SIF-AU StudentPersonal object 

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

will generate the following types and add them to the GraphQL schema: `StudentPersonal`, `PersonInfo`, `Demographics`, `EmailList`, `Email`, `Name`. If a StudentPersonal object is loaded with more fields, the schema will be updated to reflect the new content. (In fact, it will update the GraphQL schema, as it ingests the new objects.) That means that n3 does not need to know what the schemas of ingested objects are, to enable queries on them.

Currently the schemas are not namespaced. If the same tag or attribute value is used in two different schemas, with different content, n3 will treat them as a union, and will allow the attribute values of either tag in its schema. So for example, if a completely different JSON object contains:

````
        "NewObject":
        {
            "Name": {
                "nomen": "Fred" 
            }
        }
````

the definition in the schema of the Name type is updated as following, conflating the SIF and non-SIF types:

````
type Name {
  GivenName: String
  FamilyName: String
  Type: String
  nomen: String
}
````

If on the other hand "Name" is a simple type (not an array or object in JSON; single element with no attributes in XML), it will be treated as a type attribute in the GraphQL Schema, and will not be conflated with the "Name" type definition. So in the following, "Name" is left as an attribute of `courses`, and is not merged into the `Name` type:

````
    "courses": [
    {
        "Name": "Features Of Places",
        "outcomes": [
        {
            "description": "describes features of places and the connections people have with places",
            "id": "GE1-1"
        }
    }]
````

Merging types from different data models, of course, is contrary to well-managed data design, but the purpose of n3 is to be robust enough to cope with disparate data, which does not align to a single data model, and which may not have been explicitly modelled at all. If namespacing data is critical to your operations, you may need to do one of the following:

* Segregate data from different data models into different contexts
* Wrap the data in a distinct container for each data model; so all SIF objects would be mapped in `{"sif": ... }`, all xAPI objects in `{"xAPI": ...}`, etc. Because GraphQL will navigate through ingested objects from their root nodes, this guarantees that there will be no actual clashes in any predicates stored in n3: the root wrapper acts as a namespace for all its child nodes.
* Intervene in the data to prefix tags as needed: while the wrapper will prevent collisions in the stored predicates, the GraphQL schema types will still be inferred as unions if there is a name clash, as described above, unless the actual tag names are altered.

TODO: I can see this easily becoming a requirement, and I think we should allow an option to prefix at least object names according to provenance.

## n3 Schema

In contrast to the ingested objects, the GraphQL schema of n3 itself is deliberately quite thin:

````
schema {
  query: n3query
}

type n3query {
  q(qspec: QueryInput!): n3data
}

input QueryInput {
  queryType: QueryType!
  queryValue: String!
  traversal: [String!]
  filters: [FilterSpec!]
}

enum QueryType {
  findById
  findByType
  findByValue
  findByPredicate
  traversalWithId
  traversalWithValue
}

input FilterSpec {
  eq: [String!]
}
````

The n3data type, returned by any n3 GraphQL query, is the accessor for the objects ingested by n3: it contains one field for each distinct object type ingested (as identified by its root node label). For the sample data included in the n3 distribution, it is mapped as follows:

````
type n3data {
  Syllabus: [Syllabus]
  StudentPersonal: [StudentPersonal]
  TeachingGroup: [TeachingGroup]
  SchoolCourseInfo: [SchoolCourseInfo]
  TimeTableSubject: [TimeTableSubject]
  StaffPersonal: [StaffPersonal]
  StudentAttendanceTimeList: [StudentAttendanceTimeList]
  XAPI: [XAPI]
  Subject: [Subject]
  Lesson: [Lesson]
  SchoolInfo: [SchoolInfo]
  GradingAssignment: [GradingAssignment]
}
````

So any n3 GraphQuery will return zero or more instances of each of the objects seen by n3.

The query functionality is discussed immediately below.

# Queries

## Simple queries

As the schema shows, the only content the n3 GraphQL endpoint recognises is a query, `q`, with a single parameter, `qspec`, containing the details of the query. For example, the following is a query for all StaffPersonal objects on the endpoint:

````
{  
  q(qspec: {
     queryType: findByType,
     queryValue: "StaffPersonal"
    }) 
}
````

As normal on GraphQL, the query can be constrained to return only a subset of all available information. The following constraint limits the StaffPersonal objects returned to include only StafPersonal.RefId and StaffPersonal.PersonInfo.Name.FamilyName:

````
{  
  q(qspec: {
     queryType: findByType,
     queryValue: "StaffPersonal"
    }) {
      StaffPersonal {
        RefId
        PersonInfo {
          Name {
            FamilyName
          }
        }
      }
    }
}
````

Based on the sample data, this returns:

````
{
  "data": {
    "q": {
      "StaffPersonal": [
        {
          "PersonInfo": {
            "Name": {
              "FamilyName": "Kinney"
            }
          },
          "RefId": "15A1FB68-1379-4827-8AD7-4D8749010D90"
        },
       ...
      ]
    }
  }
}
````

## Parameterised queries

Queries that will be recurrently made can be parameterised, as normal in GraphQL. The foregoing query on StaffPersonal can be presented as a query separate from its parameters, as follows:

````
{
  query: 
    query teachersQuery($qspec: QueryInput!) {
      q(qspec: $qspec) {
        StaffPersonal {
          RefId
          PersonInfo {
            Name {
              FamilyName
              GivenName
            }
          }
        }
      }
    },
    variables: {
      qspec: {
        queryType: "findByType",
        queryValue: "StaffPersonal"
      }
   }
}

## Find queries

There are four find queries defined for n3 GraphQL, as specified in qSpec.queryType:

* findByType looks up the object with the type given in qSpec.queryValue:

````
{  
  q(qspec: {
     queryType: findByType,
     queryValue: "StaffPersonal"
    }) {
      StaffPersonal {
        RefId
        PersonInfo {
          Name {
            FamilyName
          }
        }
      }
    }
}
```` 

returns:

````
{
  "data": {
    "q": {
      "StaffPersonal": [
        {
          "PersonInfo": {
            "Name": {
              "FamilyName": "Kinney"
            }
          },
          "RefId": "15A1FB68-1379-4827-8AD7-4D8749010D90"
        },
...
      ]
    }
  }
}


* findById looks up the object with the ID given in qSpec.queryValue:

````
{  
  q(qspec: {
     queryType: findByID,
     queryValue: "15A1FB68-1379-4827-8AD7-4D8749010D90"
    }) {
      StaffPersonal {
        RefId
        PersonInfo {
          Name {
            FamilyName
          }
        }
      }
    }
}
```` 

returns:

````

````

findById
  findByType
  findByValue
  findByPredicate
  traversalWithId
  traversalWithValue

````