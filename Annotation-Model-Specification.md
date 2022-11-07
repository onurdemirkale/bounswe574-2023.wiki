* Example Use Case: Onur has created a question inside a Learning Space that makes a comment about a particular web page. The client creates an Annotation with the post as the body resource, and the web page as the target resource. 

* An annotation is a Web Resource. 
* An annotation typically has a single Body, however it may have 0 or more Bodies. 
* An annotation Body is a comment or other descriptive resource.  
* An annotation typically has a single target, however it may have 1 or more Targets.  
* An annotation Target is what the Body is about. 
* The Annotation also has additional descriptive properties. 

* The annotation model:

Term | Type | Description
-- | -- | --
id | Property | The identity of the Annotation.  An Annotation must have exactly 1 IRI that identifies it.
type | Relationship | The type of the Annotation.  An Annotation must have 1 or more types, and the Annotation class must be one of them.
Annotation | Class | The class for Web Annotations.  The Annotation class must be associated with an Annotation using type.
body | Relationship | The relationship between an Annotation and its Body.  There should be 1 or more body relationships associated with an Annotation but there may be 0.
target | Relationship | The relationship between an Annotation and its Target.  There must be 1 or more target relationships associated with an Annotation.

* EXAMPLE: Basic Annotation Model: 
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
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

* The person, machine or organization that creates the annotation must be given a credit. This is done through the Lifecycle Model specified in the Web Annotation Data Model.

* Lifecycle Model:

Term | Type | Description
-- | -- | --
creator | Relationship | The agent responsible for creating the resource. This may be either a human, an organization or a software agent. There should be exactly 1 creator relationship for Annotation and Body, but may be 0 or more than 1, as the resource's creator may wish to remain anonymous, or multiple agents may have worked together on it. The relationships may be associated with other resources.
created | Property | The time at which the resource was created. There should be exactly 1 created property for Annotation and Body, and must notbe more than 1. The property may be associated with other resources. The datetime must be a xsd:dateTime with the UTC timezone expressed as "Z".
generated | Property | The time at which the Annotation serialization was generated. There may be exactly 1 generated property per Annotation, and must not be more than 1. The datetime must be a xsd:dateTime with the UTC timezone expressed as "Z".
modified | Property | The time at which the resource was modified, after creation. There may be exactly 1 modified property for Annotation and Body, and must not be more than 1. The property may be associated with other resources. The datetime must be a xsd:dateTime with the UTC timezone expressed as "Z".

* EXAMPLE: Type model with the Lifecycle Model implemented:

```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno3",
  "type": "Annotation",
  "creator": "http://example.org/user1",
  "created": "2015-01-28T12:00:00Z",
  "modified": "2015-01-29T09:00:00Z",
  "generated": "2015-02-04T12:00:00Z",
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

* An annotation shall refer to part of a resource, rather than all of it, as the Target, which is called the Segment.

* A Selector shall used to describe how to determine the Segment from within the Source resource. 

* Selector Model:

Term | Type | Description
-- | -- | --
selector | Relationship | The relationship between a Specific Resource and a Selector. There may be 0 or more selector relationships associated with a Specific Resource. Multiple Selectors should select the same content, however some Selectors will not have the same precision as others. Consuming user agents must pick one of the described segments, if they are different.

TODO: A selector has not been decided yet. Refer to [issue #13](https://github.com/cemkurtoglu/bounswe574-2023/issues/13). 

## Sample Draft of w3c format for our project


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


