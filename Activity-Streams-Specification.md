Reference : [Activity Vocabulary](https://www.w3.org/TR/activitystreams-vocabulary/#dfn-question)

***

Activity Stream Annotation Mockups

<img width="478" alt="Screen Shot 2022-11-07 at 20 35 41" src="https://user-images.githubusercontent.com/16313464/200377138-664a983e-403d-4bb6-b9a3-6909eff2870e.png">



***
## Examples

User joins a colearning space

Ex. `<User> subscribed to <Channel name> X minutes ago`

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "User joined a group",
  "type": "Join",
  "subscriptionDate": "2021-06-20T11:40:39.937Z",
  "actor": {
    "type": "User",
    "name": request.user
  },
  "object": {
    "type": "CoLearning Space",
    "name": learningSpace.name,
    "id": learningSpace.id
  }
}
```

Commenting on others posts with Activity Stream approach.

Ex. `<User> <commented> on <Your> post X minutes ago `

```json

{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "User commented on a post",
  "type": "Create",
  "createdDate": quiz_question.date_created,
  "actor": {
    "type": "Person",
    "name": request.user
  },
  "object": {
    "type": "Question",
    "content": quiz_question.question
  }
}
```
Ex. `<User> <posted> on <CoLearningSpace> space X minutes ago `

```json

{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "User updated her note",
  "type": "Update",
  "actor": {
    "type": "Person",
    "name": request.user.name
  },
  "object": "http://example.org/learningspace/1/"
}
```

Ex. `<User > <solved> your quiz  X minutes ago`

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "User solved your quiz",
  "date_created": quiz.date_created
  "type": "Add",
  "actor": {
    "type": "Person",
    "name": user.name
  },
  "object": "http://example.org/colearning_quiz/1"
}

```