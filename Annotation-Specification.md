# Annotation Model Specification 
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

* The Body's text can be included as part of the Annotation to avoid having to interact with multiple systems. 

* Example Use Case: Onur writes a comment about a specific Craft Beer and wants to display it with his comment embedded. He creates an annotation using the client with his comment embedded within it, and adds that is in English and formatted using HTML.

* Embedded Textual Body:

Term | Type | Description
-- | -- | --
id | Property | The IRI that identifies the Textual Body. The Body may have exactly 1 IRI that identifies it.
type | Relationship | The type of the Textual Body resource. The Body should have the TextualBody class, and may have other classes.
TextualBody | Class | A class assigned to the Body for embedding textual resources within the Annotation. The Body should have the TextualBody class.
value | Property | The character sequence of the content of the Textual Body.There must be exactly 1 value property associated with the TextualBody.

* An annotation shall refer to part of a resource, rather than all of it, as the Target, which is called the Segment.

* A Selector shall used to describe how to determine the Segment from within the Source resource. 

* Selector Model:

Term | Type | Description
-- | -- | --
selector | Relationship | The relationship between a Specific Resource and a Selector. There may be 0 or more selector relationships associated with a Specific Resource. Multiple Selectors should select the same content, however some Selectors will not have the same precision as others. Consuming user agents must pick one of the described segments, if they are different.

* Fragment selector is a well understood mechanism for selecting a Segment which uses the fragment part of an IRI defined by the representation's media type. This allows existing and future fragment specifications to be used with Specific Resources in a consistent way. 

* A selector shall refer to the specification that defines it to define the fragment type.

* Fragment Selector Model:

Term | Type | Description
-- | -- | --
type | Relationship | The class of the Selector.FragmentSelectors must have exactly 1 type and the value must be FragmentSelector.
FragmentSelector | Class | A resource which describes the Segment through the use of the fragment component of an IRI.
value | Property | The contents of the fragment component of an IRI that describes the Segment.The FragmentSelector must have exactly 1 value property.
conformsTo | Relationship | The relationship between the FragmentSelector and the specification that defines the syntax of the IRI fragment in the value property. The Fragment Selector should have exactly 1 conformsTo link to the specification that defines the syntax of the fragment and must not have more than 1.

* It is recommended to use FragmentSelector as a consistent method compatible with other means of describing SpecificResources, rather than using the IRI with a fragment directly. 

* The following IRIs are some of the specifications that define the semantics of fragments:

Name | Fragment Specification | Description
-- | -- | --
HTML | http://tools.ietf.org/rfc/rfc3236 | [rfc3236] Example: namedSection
PDF | http://tools.ietf.org/rfc/rfc3778 | [rfc3778] Example: page=10&viewrect=50,50,640,480
Plain Text | http://tools.ietf.org/rfc/rfc5147 | [rfc5147] Example: char=0,10
XML | http://tools.ietf.org/rfc/rfc3023 | [rfc3023] Example: xpointer(/a/b/c)
RDF/XML | http://tools.ietf.org/rfc/rfc3870 | [rfc3870] Example: namedResource
CSV | http://tools.ietf.org/rfc/rfc7111 | [rfc7111] Example: row=5-7
Media | http://www.w3.org/TR/media-frags/ | [media-frags] Example: xywh=50,50,640,480
SVG | http://www.w3.org/TR/SVG/ | [SVG11] Example: svgView(viewBox(50,50,640,480))
EPUB3 | http://www.idpf.org/epub/linking/cfi/epub-cfi.html | [cfi] Example: epubcfi(/6/4[chap01ref]!/4[body01]/10[para05]/3:10)

* EXAMPLE: The Annotation Model with fragment selector implemented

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
    "type": "Text",
    "selector": {
      "type": "FragmentSelector",
      "conformsTo": "http://www.w3.org/TR/media-frags/",
      "value": "t=30,60"
    }
  }
}
```

* EXAMPLE: The Annotation Model with an Embedded Textual Body and Fragment Selector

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
    "type" : "TextualBody",
    "value" : "<p>Supreme executive derives from a mandate from the masses.</p>",
    "format" : "text/html",
    "language" : "en"
  },
  "target": {
    "source": "http://example.org/website1",
    "language": "en",
    "type": "Text",
    "selector": {
      "type": "FragmentSelector",
      "conformsTo": "http://www.w3.org/TR/media-frags/",
      "value": "t=30,60"
    }
  }
}
```

* EXAMPLE: The Annotation Model with an Embedded Textual Body and XPath Selector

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
    "type" : "TextualBody",
    "value" : "<p>Supreme executive derives from a mandate from the masses.</p>",
    "format" : "text/html",
    "language" : "en"
  },
  "target": {
    "source": "http://example.org/website1",
    "language": "en",
    "type": "Text",
    "selector": {
      "type": "XPathSelector",
      "value": "/html/body/p[2]/table/tr[2]/td[3]/span"
    }
  }
}
```

* EXAMPLE: The Annotation Model with an Embedded Textual Body and XPath Selector and Text Position Refinement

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
    "type" : "TextualBody",
    "value" : "<p>Supreme executive derives from a mandate from the masses.</p>",
    "format" : "text/html",
    "language" : "en"
  },
  "target": {
    "source": "http://example.org/website1",
    "language": "en",
    "type": "Text",
    "selector": {
      "type": "XPathSelector",
      "value": "/html/body/p[2]/table/tr[2]/td[3]/span"
      "refinedBy": {
        "type": "TextPositionSelector",
        "start": 6,
        "end": 27
      }
    }
  }
}
```

# Annotation Mockups 

## Annotations Toggle
<img width="490" alt="image" src="https://user-images.githubusercontent.com/77227440/207089351-cd0c5f12-2d02-401d-b05a-2412f665f170.png">

## Annotate an Image Target using Textual Body
<img width="489" alt="image" src="https://user-images.githubusercontent.com/77227440/207089493-ed7e3887-4cf7-45e2-866a-dc756df20bc6.png">

# Annotation Sequence Diagram

```mermaid
sequenceDiagram
    View->>+Template: Render HTML
    Template-->>-View: Submit Annotation Form
    View->>+View: Validate Annotation Model
    View->>+Annotation Server: Post Annotation using Request Library
```