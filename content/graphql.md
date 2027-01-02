# GraphQL

## Practical definition

- GraphQL is a specification for describing and querying APIs with a typed schema.
- An API is typically exposed at one HTTP endpoint. Queries are commonly sent with `POST`; `GET` can be used for
  read-only queries.
- The request body is JSON containing `query`, optional `variables`, and optional `operationName`.

## What other protocols do not specify

- GraphQL defines `subscription` operations for streaming real-time updates.

## How it is different from other ways

- A schema is required and acts as the API contract.
- The schema supports strong typing, validation, and tooling such as autocomplete and generated types.

## Introspection

- Introspection queries return the schema's type system: types, fields, arguments, directives, and deprecation
  information.
- Introspection does **not** expose resolver implementations or backend response data.
- SDL (Schema Definition Language) is the human-readable syntax for a schema.

```graphql
type Book {
  id: ID!
  title: String!
  author: String!
}
type Query {
  getAllBooks: [Book!]!
  getBookById(id: ID!): Book
  getAvailableBooks: [Book!]!
}
type Mutation {
  addBook(
    title: String!,
    author: String!,
    genre: String!,
    publicationYear: Int!
    ): Book!
  updateBook(
    id: ID!,
    title: String,
    author: String,
    genre: String,
    publicationYear: Int
    ): Book!
  deleteBook(id: ID!): Book!
  lendBook(
    id: ID!,
    borrower: String!, dueDate: String!
    ): Book!
  returnBook(id: ID!): Book!
}
schema {
  query: Query
  mutation: Mutation
}
```

## Tools

- GraphiQL
- GraphQL Language Server

## Query

```graphql
query IntrospectionQuery {
  __schema {
    queryType { name }
    mutationType { name }
    subscriptionType { name }
    types {
      ...FullType
    }
    directives {
      name
      description
      locations
      args {
        ...InputValue
      }
    }
  }
}
```

## Schema

Built in Scalars

- String
- Int
- Float
- ID
- Boolean

directives - additional information

## Reference

- What is GraphQL - <https://www.ibm.com/think/topics/graphql>
- <https://www.howtographql.com/basics/1-graphql-is-the-better-rest>
- <https://graphql.com>
- <https://graphql.org>
