1. Install **gqlgen**

go get -tool github.com/99designs/gqlgen
```cmd
go get -tool github.com/99designs/gqlgen
go tool gqlgen init
```

2. Write your GraphQL types in graph/schema.graphqls:
```graphql
   type User {
       id: ID!
       name: String!
       age: Int
   }

    type Query {
        users: [User!]!
    }
```


3. Generate the Go code by running:bash
```cmd
go tool gqlgen generate
```