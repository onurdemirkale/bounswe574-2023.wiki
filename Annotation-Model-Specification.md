* Example Use Case: Onur has created a question inside a Learning Space that makes a comment about a particular web page. The client creates an Annotation with the post as the body resource, and the web page as the target resource. 

* An annotation is a Web Resource. 
* An annotation typically has a single Body, however it may have 0 or more Bodies. 
* An annotation Body is a comment or other descriptive resource.  
* An annotation typically has a single target, however it may have 1 or more Targets.  
* An annotation Target is what the Body is about. 
* The Annotation also has additional descriptive properties. 
    * The annotation model shall also include the ‘createdBy’ attribute.  
    * The annotation model shall also include the ‘createdDate’ attribute. 
    * The annotation model shall also include the ‘createdIn’ attribute, which is a reference to the Learning Space it has been created inside. 

* The annotation model:

Term | Type | Description
-- | -- | --
id | Property | The identity of the Annotation.  An Annotation must have exactly 1 IRI that identifies it.
createdBy | Relationship | The user model that has created the annotation.
createdDate | Date | The date the annotation is created in UTC format, adhering to Django standards.
createdIn | Relationship | The Learning Space model that the annotation was created in.
type | Relationship | The type of the Annotation.  An Annotation must have 1 or more types, and the Annotation class must be one of them.
Annotation | Class | The class for Web Annotations.  The Annotation class must be associated with an Annotation using type.
body | Relationship | The relationship between an Annotation and its Body.  There should be 1 or more body relationships associated with an Annotation but there may be 0.
target | Relationship | The relationship between an Annotation and its Target.  There must be 1 or more target relationships associated with an Annotation.

* EXAMPLE: Basic Annotation Model: 
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "createdBy": "<user-id>",
  "createdDate": "2021-06-20T11:40:39.937Z",
  "createdIn": "<learning-space-id>",
  "type": "Annotation",
  "body": {},
  "target": {}
}
```

* The Target resource is always an External Web Resource. 
* The Body may be embedded within the Annotation. 
* Annotations can be used to link different web systems together, being referenced as the Body and Target. 
* Web Resources are identified with a IRI and have various properties, often including a format or language for the resource's content.  
* Example Use Case: Onur creates a post under the Craft Beer Learning Space about fermentation method of a specific type of beer, in which he uses the fermentation process obtained from the Yeasts Learning Space. He then creates an Annotation with the beer fermentation method as the body and the fermentation process as the target.  

* Body and Target model:

Term | Type | Description
-- | -- | --
id | Property | The IRI that identifies the Body or Target resource.  Bodies or Targets which are External Web Resources must have exactly 1 id with the value of the resource's IRI.
language | Property | The language of the Web Resource's content.  The Body or Target should have exactly 1 language associated with it, but may have 0 or more, for example if the language cannot be identified or the resource contains a mix of languages. The value of the property should be a language code following the [bcp47] specification.
type | Relationship | The type of the Body or Target resource.  The Body or Target may have 1 or more types, and if so, the value should be drawn from the list of classes below, but may come from other vocabularies.

* Type model:

Term | Type | Description
-- | -- | --
Dataset | Class | The class for a resource which encodes data in a defined structure.
Image | Class | The class for image resources, primarily intended to be seen.
Video | Class | The class for video resources, with or without audio.
Sound | Class | The class for a resource primarily intended to be heard.
Text | Class | The class for a resource primarily intended to be read.

* EXAMPLE: Typing of Body and Target
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno3",
  "type": "Annotation",
  "createdBy": "<user-id>",
  "createdDate": "2021-06-20T11:40:39.937Z",
  "createdIn": "<learning-space-id>",
  "body": {
    "id": "http://example.org/video1",
    "language": "en",
    "type": "Video"
  },
  "target": {
    "id": "http://example.org/website1",
    "language": "en",
    "type": "Text"
  }
}
```

## Sample Draft of w3c format for our project

Get all CoLearning Spaces (explore_view)
```json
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

```json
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



