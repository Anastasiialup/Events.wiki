# Testing the API with GraphQL Playground
You can test the API head-to-head through the GraphQL Playground, available at: [http://localhost:3000/graphql](http://localhost:3000/graphql).

## Mutation Example
Butt of the new approach:

```graphql
mutation CreateEvent($eventInput: EventInput!) {
 createEvent(createEventInput: $eventInput) {
 _id
 title
 date
 location
 }
}
```

## Variables
```json
{
 "eventInput": {
 "title": "Test run",
 "date": "2025-03-01T18:00:00.000Z",
 "location": "Kiev, Ukraine"
 }
}
```

#NeedHelp?
For support, contact: **support@event-platform.com**
You can report the issue or submit an idea via **GitHub Issues**.