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

* A common method for selecting elements that supports the Document Object Model (DOM) such as HTML is to use an XPath selection. 

* XPath Selector Model:

Term | Type | Description
-- | -- | --
type | Relationship | The class of the Selector.XPath Selectors must have exactly 1 type and the value must be XPathSelector.
XPathSelector | Class | The type of the XPath Selector resource. XPath Selectors must have this class associated with them.
value | Property | The xpath to the selected segment. There must be exactly 1 value associated with an XPath Selector.

* EXAMPLE: Annotating a target Image with an XPath Selector and a Textual Body

```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "63b2b167f86376f89fdbbf92",
  "type": "Annotation",
  "creator": "http://swe574-load-balancer-928809469.eu-central-1.elb.amazonaws.com/user/1",
  "created": "2023-01-02T10:26:47.514204Z",
  "modified": "2023-01-02T10:26:47.514223Z",
  "generated": "2023-01-02T10:26:47.514228Z",
  "body": {
    "type": "TextualBody",
    "value": "An image of various types of craft beers. A bright beer with a light consistency can be seen in the middle.",
    "format": "text/html",
    "language": "en"
  },
  "target": {
    "source": "http://swe574-load-balancer-928809469.eu-central-1.elb.amazonaws.com/",
    "type": "Image",
    "selector": {
      "type": "XPathSelector",
      "value": "BODY/DIV[1]/DIV[1]/DIV[2]/DIV[2]/DIV[1]/IMG[1]"
    }
  }
}

```

* However, it is usually necessary to specify the segment of interest of a resource as a selection of a selection, rather than as a selection of the complete resource. This is achieved by targeting the value through another selector under the 'refinedBy' attribute.

* Refinement Model:

Term | Type | Description
-- | -- | --
refinedBy | Relationship | The relationship between a broader selector and the more specific selector that should be applied to the results of the first. A Selector may be refinedBy 1 or more other Selectors. If more than 1 is given, then they are considered to be alternatives that will result in the same selection.

* Text Position Selector is ideal for targeting a text element and selecting the highlighted part.

* Text Position Selector Model:

Term | Type | Description
-- | -- | --
type | Relationship | The class of the Selector.Text Position Selectors must have exactly 1 type and the value must be TextPositionSelector.
TextPositionSelector | Class | The class for a Selector which describes a range of text based on its start and end positions. The TextPositionSelector must have this class associated with it.
start | Property | The starting position of the segment of text. The first character in the full text is character position 0, and the character is included within the segment. Each TextPositionSelector must have exactly 1 start property, and the value must be a non-negative integer.
end | Property | The end position of the segment of text. The character is not included within the segment. Each TextPositionSelector must have exactly 1 end property, and the value must be a non-negative integer.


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