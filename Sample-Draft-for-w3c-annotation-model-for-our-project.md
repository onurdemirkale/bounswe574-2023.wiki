Get all CoLearning Spaces (explore_view)
```
{
      "@context": "http://www.w3.org/ns/anno.jsonld",
      "type": "View",
      "summary": "Some user is seeing the CoLearning Spaces in the system"
      "body": {
        "type": "QuerySet",
        "learning_spaces": learningSpaces
      }, {
        "type": "Boolean",
        "user_authenticated": user_authenticated
      }, {
        "type": "id",
        "user_id": user_id
      }
    }

```

Get Specific Learning Space (learning_space_view)

```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno3",
  "summary": "Authenticated user is seeing a CoLearning Space"
  "type": "View",
  "createdBy": learningSpace.created_by,
  "createdDate": learningSpace.date_created,
  "createdIn": learningSpace.id,
  "body": {
    "id": learningSpace.id,
    "language": "en",
    "type": "Learning Space",
    "quizzes": quizzes

  },
  "target": {
    // "id": "http://example.org/website1",
    // "language": "en",
    // "type": "Text"
  }
}
```
