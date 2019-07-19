# Metadata Properties relationships


## E - Educational

Equivalences betwen each Key and the LRM, Schema, Lom and DC name.


| Cod   | Field                  | LRMI                 | Schema.org     | LOM                  | DC
| ----- | ---------------------- | -------------------- | -------------- | -------------------- | --
| E1-0  | Interactivity Type     | interactivityType    | --             | interactivityType    | --
| E2-0  | Learning Resource Type | learningResourceType | --             | learningResourceType | DC.type
| E3-0  | Interactivity Level    | --                   | --             | interactivityLevel   | --
| E4-0  | Semantic Density       | --                   | --             | semanticDensity      | --
| E5-0  | Intended End User Role | EducationalAudience  | --             | intendedEndUserRole  | --
| E6-0  | Context                | educationalUse       | --             | context              | --
| E7-0  | Typical Age Range      | typicalAgeRange      | --             | typicalAgeRange      | --
| E8-0  | Difficulty             | --                   | --             | difficulty           | --
| E9-0  | Typical Learning Time  | timeRequired         | --             | typicalLearningTime  | --
| E10-0 | Description            | --                   | -- description | description          | --
| E11-0 | Language               | --                   | --             | language             | --
| E12-0 | Cognitive Process      | --                   | --             | cognitiveProcess (ES)| --

# Fields Definitions

This category groups the general information that describes this resource as a whole.
## Educational

| Source  | Field                  | Definitions | --
| ------- | ---------------------- | ----------- | --
| ------- | Interactivity Type     | Predominant mode of learning supported by this learning object. | active, expositive, mixed
| ------- | Learning Resource Type | Specific kind of learning object. The most dominant kind shall be first. | exercise, diagram, figure, index, slide, problem statement, lecture, narrative text, table, graph, experiment, simulation, questionnaire, exam, self assessment (Spanish version have much more options)
| ------- | Interactivity Level    | The degree of interactivity characterizing this learning object. Interactivity in this context refers to the degree to which the learner can influence the aspect or behavior of the learning object. | very low, low, medium, high, very high
| ------- | Semantic Density       | The degree of conciseness of a learning object. The semantic density of a learning object may be estimated in terms of its size, span, or—in the case of self-timed resources such as audio or video— duration. | very low, low, medium, high, very high (NO UTILIZAR)
| ------- | Intended End User Role | Principal user(s) for which this learning object was designed, most dominant first. | learner, author, teacher, manager (Spanish version have much more options)
| ------- | Context                | The principal environment within which the learning and use of this learning object is intended to take place. | school, higher education, training, other
| ------- | Typical Age Range      | Age of the typical intended user. This data element shall refer to developmental age, if that would be different from chronological age. | --
| ------- | Difficulty             | How hard it is to work with or through this learning object for the typical intended target audience. | very easy, easy, medium, difficult, very difficult
| ------- | Typical Learning Time  | Approximate or typical time it takes to work with or through this learning object for the typical intended target audience. | --
| ------- | Description            | Comments on how this learning object is to be used. | --
| ------- | Language               | The human language used by the typical intended user of this learning object. | ISO 639
| ------- | Cognitive Process      | -- | (Spanish version have options)

* Tag: Use a separate tag element for each term or phrase, avoiding lengthy phrases.
* Publisher: If a SEO plugin is activated, it uses the Organization value.

# Vocabulary recommendations

Key options Definitions

**Catalog** Vocabulary Recommendations
* **URI Uniform Resource Identifier**: A character string used to identify a resource (such as a file) from anywhere on the Internet by type and location (URL).
* **ISBN International Standard Book Number**: The ISBN is a ten-digit number that is used to identify books and similar publications.
* **ISSN International Standard Serial Number**: The ISSN is an eight-digit number that identifies periodical publications, including electronic serials.

**Structure** Vocabulary Recommendations
* **atomic**: Any resource that is a raw media file or fragment, or corresponds with a level-1 resource as defined under Aggregation Level.
* **collection**: Any set of resources with no established relationships or defined links between them.
* **networked**: Any set of resources that are interrelated in a manner that is neither clearly hierarchical nor linear, or where relationships exist but are not clearly or consistently specified.
* **hierarchical**: Any set of resources that are interrelated with a logical tree structure, or which can be decomposed into resources that are themselves aggregate in nature.
* **linear**: Any set of resources that are interrelated as a single sequence.

**Aggregation Level**  Vocabulary Recommendations
* **1 (raw media data or fragments)** This value refers to any resource that cannot be further and easily decomposed into component resources. This level of granularity corresponds to the Asset category in the SCORM (1.3) Content Aggregation Model.
* **2 (a collection of level-1 learning objects)** This value includes Zip and other packages that can be accessed as individual files, where those files together form a single aggregate resource. It also includes a single Web page (or HTML file) that might incorporate one or more images. This level of granularity corresponds with, but is not limited to the SCO (Shareable Content Object) category in the SCORM (1.2) Content Aggregation Model.
* **3 (a collection of level-2 learning objects)** This value refers to resources that can be decomposed into two or more resources that are themselves collections of raw data or fragments. This level of aggregation would include a set of Web pages (or a Website), where one or more of those Web pages incorporates images or other resources.
Although the LOM provides the example of a course as corresponding to this level of aggregation, it is conceivable that a course may, in practice, consist of several third-level aggregations. This level of granularity corresponds, but is not limited, to the Content Aggregation category in the SCORM (1.3) Content Aggregation Model.
* **4 (the largest level of granularity)** This value simply refers to any resource that incorporates more than two levels of combination or aggregation. In this case, a level-4 resource would be a combination of other resources that are themselves not entirely decomposable into raw media fragments. A level-4 resource can also be a collection of other level-4 resources. These aggregations of multiple aggregate objects may compose, but are not limited to, courses or certificate
programs.
