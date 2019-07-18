That files will make possible: The creation of SM Descriptions
* Metadata Properties relationships


## A - General
This category groups the general information that describes this learning object as a whole.

| Cod    | Field                  | LOM              | LRMI    | Schema               | DC
| ------ | ---------------------- | ---------------- | ------- | -------------------- | --
| A1-1   | Identifier: URI        | identifier       | NA      | NA                   | NA
| A1.1-1 |  └Catalog              | catalog          | --      | --                   | --
| A1.2-1 |  └Entry                | entry            | --      | --                   | DC.identifier
| A1-2   | Identifier: ISSN       | identifier       | NA      | issn (1)             | NA
| A1.1-2 |  └Catalog              | catalog          | --      | --                   | --
| A1.2-2 |  └Entry                | entry            | --      | --                   | DC.identifier
| A1-3   | Identifier: ISBN       | identifier       | NA      | isbn (2)             | NA
| A1.1-3 |  └Catalog              | catalog          | --      | --                   | --
| A1.2-3 |  └Entry                | entry            | --      | --                   | DC.identifier
| A1-4   | Identifier: eBook ISBN | identifier       | NA      | isbn (2)             | NA
| A1.1-4 |  └Catalog              | catalog          | --      | --                   | --
| A1.2-4 |  └Entry                | entry            | --      | --                   | DC.identifier
| A2-0   | Title                  | title            | --      | Headline             | DC.title
| A3-0   | Language               | language         | --      | inLanguage           | DC.language
| A4-0   | Description            | description      | --      | description          | DC.description
| A5-0   | Keyword                | keyword          | --      | keywords             | DC.subject (ARTICLESECTION SCHEMA)
| A6.1   | Coverage: place        | coverage         | --      | spatialCoverage      | DC.coverage
| A6.2   | Coverage: time         | coverage         | --      | temporalCoverage     | DC.coverage
| A7-0   | Structure              | structure        | --      | --                   | --
| A8-0   | Aggregation Level      | aggregationLevel | --      | --                   | --
| AX     | Family Friendly        | --               | --      | isFamilyFriendly     | --
| A      | Position               | --               | --      | position             | --
| A      | Publishing Principles  | --               | --      | publishingPrinciples | --
| A      | Content                | --               | --      | text/articleBody*    | --
| A      | Image                  | --               | --      | image                | --
| AX-0   | Secondary Title        | --               | --      | alternativeHeadline  | --
| AX     | Word Count             | --               | --      | WordCount (5)        | --

* 1 WebSite; Blog
* 2 book
* 3 - numberOfPages - book
* 4 articleBody - article
* 5 Article

## B - Life Cycle
This category describes the history and current state of this learning object and those entities that have affected this learning object during its evolution.

| Cod     | Field                         | LOM        | LRMI    | Schema.org         | DC
| ------- | ----------------------------- | ---------- | ------- | ------------------ | --
| B1-0    | Version                       | version    | --      | bookEdition (1)    | --
| B2-0    | Status                        | status     | --      | --                 | --
| B3-1    | Contribute: Author            | contribute | NA      | NA                 | NA
| B3.1-1  |  └Role                        | role       | NA      | NA                 | NA
| B3.2-1  |  └Entity                      | entity     | --      | author             | DC.creator
| B3.3-1  |  └Date                        | date       | --      | --                 | DC.date??
| B3-2    | Contribute: contributor       | contribute | NA      | NA                 | NA
| B3.1-2  |  └Role                        | role       | NA      | NA                 | NA
| B3.2-2  |  └Entity                      | entity     | --      | contributor        | DC.contributor
| B3.3-2  |  └Date                        | date       | --      | --                 | DC.date??
| B3-3    | Contribute: initiator         | contribute | NA      | NA                 | NA
| B3.1-3  |  └Role                        | role       | NA      | NA                 | NA
| B3.2-3  |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-3  |  └Date                        | date       | --      | created??          | DC.date??
| B3-4    | Contribute: terminator        | contribute | NA      | NA                 | NA
| B3.1-4  |  └Role                        | role       | NA      | NA                 | NA
| B3.2-4  |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-4  |  └Date                        | date       | --      | created??          | DC.date??
| B3-5    | Contribute: validator         | contribute | NA      | NA                 | NA
| B3.1-5  |  └Role                        | role       | NA      | NA                 | NA
| B3.2-5  |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-5  |  └Date                        | date       | --      | created??          | DC.date??
| B3-6    | Contribute: content provider  | contribute | NA      | NA                 | NA
| B3.1-6  |  └Role                        | role       | NA      | NA                 | NA
| B3.2-6  |  └Entity                      | entity     | --      | provider           | DC.contributor
| B3.3-6  |  └Date                        | date       | --      | --                 | DC.date??
| B3-7    | Contribute: script writer     | contribute | NA      | NA                 | NA
| B3.1-7  |  └Role                        | role       | NA      | NA                 | --
| B3.2-7  |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-7  |  └Date                        | date       | --      | created??          | DC.date??
| B3-8    | Contribute: instructional designer | contribute | NA      | NA            | NA
| B3.1-8  |  └Role                        | role       | NA      | NA                 | NA
| B3.2-8  |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-8  |  └Date                        | date       | --      | created??          | DC.date??
| B3-9    | Contribute: subject matter expert | contribute | NA      | NA             | NA
| B3.1-9  |  └Role                        | role       | NA      | NA                 | NA
| B3.2-9  |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-9  |  └Date                        | date       | --      | created??          | DC.date??
| B3-10   | Contribute: technical implementer | contribute | NA      | NA             | NA
| B3.1-10 |  └Role                        | role       | NA      | NA                 | NA
| B3.2-10 |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-10 |  └Date                        | date       | --      | created??          | DC.date??
| B3-11   | Contribute: technical validator | contribute | NA      | NA               | NA
| B3.1-11 |  └Role                        | role       | NA      | NA                 | NA
| B3.2-11 |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-11 |  └Date                        | date       | --      | created??          | DC.date??
| B3-12   | Contribute: educational validator | contribute | NA      | NA             | NA
| B3.1-12 |  └Role                        | role       | NA      | NA                 | NA
| B3.2-12 |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-12 |  └Date                        | date       | --      | created??          | DC.date??
| B3-13   | Contribute: graphical designer | contribute | NA      | illustrator       | NA
| B3.1-13 |  └Role                        | role       | NA      | NA                 | NA
| B3.2-13 |  └Entity                      | entity     | --      | creator              | DC.contributor
| B3.3-13 |  └Date                        | date       | --      | created??          | DC.date??
| B3-14   | Contribute: editor            | contribute | NA      | NA                 | NA
| B3.1-14 |  └Role                        | role       | NA      | NA                 | NA
| B3.2-14 |  └Entity                      | entity     | --      | editor             | DC.contributor
| B3.3-14 |  └Date                        | date       | --      | --                 | DC.date??
| B3-15   | Contribute: publisher         | contribute | NA      | NA                 | NA
| B3.1-15 |  └Role                        | role       | NA      | NA                 | NA
| B3.2-15 |  └Entity                      | entity     | --      | publisher          |DC.publisher
| B3.3-15 |  └Date                        | date       | --      | --                 | DC.date??
| BX      | Organization                  |            | --      | sourceOrganization | --
| BX      | Creation date                 | --         | --      | dateCreated        | --
| BX      | Modification date             | --         | --      | dateModified       | --
| BX      | Published date                | --         | --      | datePublished      | --

* 1 book

## C - Meta-Metadata
This category describes this metadata record itself.
This category describes how the metadata instance can be identified, who created this metadata instance, how, when, and with what references.

| Cod    | Field           | LOM            | LRMI | Schema.org      | DC
| ------ | --------------- | -------------- | ---- | --------------- | --
| C1-0   | Identifier      | identifier     | NA   | NA              | NA
| C1.1-0 |  └Catalog       | catalog        | --   | --              | --
| C1.2-0 |  └Entry         | entry          | --   | --              | --
| C2-0   | Contribute      | contribute     | NA   | NA              | NA
| C2.1-0 |  └Role          | role           | --   | --              | --
| C2.2-0 |  └entity        | entity         | --   | sdPublisher     | --
| C2.3-0 |  └Date          | date           | --   | sdDatePublished | --
| C3-0   | Metadata Schema | metadataSchema | --   | schemaVersion   | --
| C4-0   | Language        | language       | --   | --              | --

## D - Technical
This category describes the technical requirements and characteristics of this learning object.

| Cod      | Field                       | LOM                       | LRMI | Schema.org | DC
| -------- | --------------------------- | ------------------------- | ---- | ---------- | --
| D1-0     | Format                      | format                    | --   | --         | DC.format
| D2-0     | Size                        | size                      | --   | --         | --
| D3-0     | Location                    | location                  | --   | --         | --
| D4-0     | Requirement                 | requirement               | NA   | NA         | NA
| D4.1-1   |  └OrComposite               | orComposite               | NA   | NA         | NA
| D4.1.1-1 |    └Type                    | type                      | --   | --         | --
| D4.1.2-1 |    └Name: Edge              | name                      | --   | --         | --
| D4.1.3-1 |    └Minimum Version         | minimumVersion            | --   | --         | --
| D4.1.4-1 |    └Maximum Version         | maximumVersion            | --   | --         | --
| D4.1-2   |  └OrComposite               | orComposite               | NA   | NA         | NA
| D4.1.1-2 |    └Type                    | type                      | --   | --         | --
| D4.1.2-2 |    └Name: Firefox           | name                      | --   | --         | --
| D4.1.3-2 |    └Minimum Version         | minimumVersion            | --   | --         | --
| D4.1.4-2 |    └Maximum Version         | maximumVersion            | --   | --         | --
| D4.1-3   |  └OrComposite               | orComposite               | NA   | NA         | NA
| D4.1.1-3 |    └Type                    | type                      | --   | --         | --
| D4.1.2-3 |    └Name: Firefox mobile    | name                      | --   | --         | --
| D4.1.3-3 |    └Minimum Version         | minimumVersion            | --   | --         | --
| D4.1.4-3 |    └Maximum Version         | maximumVersion            | --   | --         | --
| D4.1-4   |  └OrComposite               | orComposite               | NA   | NA         | NA
| D4.1.1-4 |    └Type                    | type                      | --   | --         | --
| D4.1.2-4 |    └Name: Chrome            | name                      | --   | --         | --
| D4.1.3-4 |    └Minimum Version         | minimumVersion            | --   | --         | --
| D4.1.4-4 |    └Maximum Version         | maximumVersion            | --   | --         | --
| D4.1-5   |  └OrComposite               | orComposite               | NA   | NA         | NA
| D4.1.1-5 |    └Type                    | type                      | --   | --         | --
| D4.1.2-5 |    └Name: Chrome mobile     | name                      | --   | --         | --
| D4.1.3-5 |    └Minimum Version         | minimumVersion            | --   | --         | --
| D4.1.4-5 |    └Maximum Version         | maximumVersion            | --   | --         | --
| D4.1-6   |  └OrComposite               | orComposite               | NA   | NA         | NA
| D4.1.1-6 |    └Type                    | type                      | --   | --         | --
| D4.1.2-6 |    └Name: Safari            | name                      | --   | --         | --
| D4.1.3-6 |    └Minimum Version         | minimumVersion            | --   | --         | --
| D4.1.4-6 |    └Maximum Version         | maximumVersion            | --   | --         | --
| D5-0     | Installation Remarks        | installationRemarks       | --   | --         | --
| D6-0     | Other Platform Requirements | otherPlatformRequirements | --   | --         | --
| D7-0     | Duration                    | duration                  | --   | --         | --

* Book: bookFormat #

## E - Educational

| Cod   | Field                  | LOM                  | LRMI                 | Schema.org | DC
| ----- | ---------------------- | -------------------- | -------------------- | ---------- | --
| E1-0  | Interactivity Type     | interactivityType    | interactivityType    | --         | --
| E2-0  | Learning Resource Type | learningResourceType | learningResourceType | --         | DC.type
| E3-0  | Interactivity Level    | interactivityLevel   | --                   | --         | --
| E4-0  | Semantic Density       | semanticDensity      | --                   | --         | --
| E5-0  | Intended End User Role | intendedEndUserRole  | EducationalAudience  | --         | --
| E6-0  | Context                | context              | educationalUse       | --         | --
| E7-0  | Typical Age Range      | typicalAgeRange      | typicalAgeRange      | --         | --
| E8-0  | Difficulty             | difficulty           | --                   | --         | --
| E9-0  | Typical Learning Time  | typicalLearningTime  | timeRequired         | --         | --
| E10-0 | Description            | description          | --                   | -- description | --
| E11-0 | Language               | language             | --                   | --         | --
| E12-0 | Cognitive Process      | cognitiveProcess (ES)| --                   | --         | --

## F - Rights
This category describes the intellectual property rights and conditions of use for this learning object.

| Cod    | Field                            | LOM                           | LRMI         | Schema.org          | DC
| ------ | -------------------------------- | ----------------------------- | ------------ | ------------------- | --
| F1-0   | Cost                             | cost                          | --           | isAccessibleForFree | --
| F2-0   | Copyright and Other Restrictions | copyrightAndOtherRestrictions | --           | --                  | --
| F3-0   | Description                      | description                   | useRightsUrl | license             | DC.rights
| F4-0   | Access                           | access (ES)                   | NA           | NA                  | NA
| F4.1-0 |  └Access Type                    | accessType (ES)               | --           | --                  | --
| F4.2-0 |  └Description                    | description (ES)              | --           | --                  | --
| FX     | Copyright Holder                 | --                            | --           | copyrightHolder     | --
| FX     | Copyright Year                   | --                            | --           | copyrightYear       | --
| FX     | --                               | --                            | --           |  



## G - Relation
This category defines the relationship between this learning object and other learning objects, if any.

| Cod      | Field                | LOM         | LRMI         | Schema.org | DC
| -------- | -------------------- | ----------- | ------------ | ---------- | --
| G1-0     | Kind: ispartof       | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: haspart        | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: isversionof    | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: hasversion     | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: isformatof     | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: hasformat      | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: references     | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: isreferencedby | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: isbasedon      | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | isBasedOnUrl | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: isbasisfor     | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: requires       | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --         | --
| G2.2-0   |  └Description        | description | --           | --         | --
| G1-0     | Kind: isrequiredby   | kind        | --           | --         | DC.*relation*
| G2-0     | Resource             | resource    | --           | --         | DC.source
| G2.1-0   |  └Identifier         | identifier  | --           | --         | --
| G2.1.1-0 |    └Catalog          | catalog     | --           | --         | --
| G2.1.2-0 |    └Entry            | entry       | --           | --                | --
| G2.2-0   |  └Description        | description | --           | --                | --
| GX       | Translated from      |             | --           | translationOfWork | --
| GX       | Translations         |             | --           | workTranslation   | --
| GX       | Blog Posts           | --          | --           | blogPost (1)      | --

* 1 Blog

## H - Annotation
This category provides comments on the educational use of this learning object, and information on when and by whom the comments were created.

| Cod  | Field       | LOM         | LRMI | Schema.org | DC
| ---- | ----------- | ----------- | ---- | ---------- | --
| H1-0 | Entity      | entity      | --   | --         | --
| H2-0 | Date        | date        | --   | --         | --
| H3-0 | Description | description | --   | backstory (1) | --

* Article

## I - Classification
This category describes where this learning object falls within a particular classification system.

| Cod      | Field                          | LOM         | LRMI                   | Schema.org      | DC
| -------- | ------------------------------ | ----------- | ---------------------- | --------------- | --
| I1-1     | Purpose: discipline            | purpose     | --                     | --              | --
| I2-1     | Taxon Path                     | taxonpath   | educationalAlignment   | AlignmentObject | NA
| I2.1-1   |  └Source                       | source      | --                     | --              | --
| I2.2-1   |  └Taxon                        | taxon       | NA                     | NA              | NA
| I2.2.1-1 |    └Id                         | id          | --                     | --              | --
| I2.2.2-1 |    └Entry                      | entry       | --                     | --              | --
| I3-1     | Description                    | description | --                     | --              | --
| I4-1     | Keyword                        | keyword     | --                     | --              | --
| I1-2     | Purpose: prerequisite          | purpose     | --                     | --              | --
| I2-2     | Taxon Path                     | taxonpath   | educationalAlignment   | AlignmentObject | NA
| I2.1-2   |  └Source                       | source      | --                     | --              | --
| I2.2-2   |  └Taxon                        | taxon       | NA                     | NA              | NA
| I2.2.1-2 |    └Id                         | id          | --                     | --              | --
| I2.2.2-2 |    └Entry                      | entry       | --                     | --              | --
| I3-2     | Description                    | description | --                     | --              | --
| I4-2     | Keyword                        | keyword     | --                     | --              | --
| I1-3     | Purpose: educational objective | purpose     | --                     | --              | --
| I2-3     | Taxon Path                     | taxonpath   | educationalAlignment   | AlignmentObject | NA
| I2.1-3   |  └Source                       | source      | --                     | --              | --
| I2.2-3   |  └Taxon                        | taxon       | NA                     | NA              | NA
| I2.2.1-3 |    └Id                         | id          | --                     | --              | --
| I2.2.2-3 |    └Entry                      | entry       | --                     | --              | --
| I3-3     | Description                    | description | --                     | --              | --
| I4-3     | Keyword                        | keyword     | --                     | --              | --
| I1-4     | Purpose: accessibility restrictions | purpose     | --                     | --              | --
| I2-4     | Taxon Path                     | taxonpath   | educationalAlignment   | AlignmentObject | NA
| I2.1-4   |  └Source                       | source      | --                     | --              | --
| I2.2-4   |  └Taxon                        | taxon       | NA                     | NA              | NA
| I2.2.1-4 |    └Id                         | id          | --                     | --              | --
| I2.2.2-4 |    └Entry                      | entry       | --                     | --              | --
| I3-4     | Description                    | description | --                     | --              | --
| I4-4     | Keyword                        | keyword     | --                     | --              | --
| I1-5     | Purpose: educational level     | purpose     | --                     | --              | --
| I2-5     | Taxon Path                     | taxonpath   | educationalAlignment   | AlignmentObject | NA
| I2.1-5   |  └Source                       | source      | --                     | --              | --
| I2.2-5   |  └Taxon                        | taxon       | NA                     | NA              | NA
| I2.2.1-5 |    └Id                         | id          | --                     | --              | --
| I2.2.2-5 |    └Entry                      | entry       | --                     | --              | --
| I3-5     | Description                    | description | --                     | --              | --
| I4-5     | Keyword                        | keyword     | --                     | --              | --
| I1-6     | Purpose: skill level           | purpose     | --                     | --              | --
| I2-6     | Taxon Path                     | taxonpath   | educationalAlignment   | AlignmentObject | NA
| I2.1-6   |  └Source                       | source      | --                     | --              | --
| I2.2-6   |  └Taxon                        | taxon       | NA                     | NA              | NA
| I2.2.1-6 |    └Id                         | id          | --                     | --              | --
| I2.2.2-6 |    └Entry                      | entry       | --                     | --              | --
| I3-6     | Description                    | description | --                     | --              | --
| I4-6     | Keyword                        | keyword     | --                     | --              | --
| I1-7     | Purpose: security level        | purpose     | --                     | --              | --
| I2-7     | Taxon Path                     | taxonpath   | educationalAlignment   | AlignmentObject | NA
| I2.1-7   |  └Source                       | source      | --                     | --              | --
| I2.2-7   |  └Taxon                        | taxon       | NA                     | NA              | NA
| I2.2.1-7 |    └Id                         | id          | --                     | --              | --
| I2.2.2-7 |    └Entry                      | entry       | --                     | --              | --
| I3-7     | Description                    | description | --                     | --              | --
| I4-7     | Keyword                        | keyword     | --                     | --              | --
| I1-8     | Purpose: competency            | purpose     | --                     | --              | --
| I2-8     | Taxon Path                     | taxonpath   | educationalAlignment   | AlignmentObject | NA
| I2.1-8   |  └Source                       | source      | --                     | --              | --
| I2.2-8   |  └Taxon                        | taxon       | NA                     | NA              | NA
| I2.2.1-8 |    └Id                         | id          | --                     | --              | --
| I2.2.2-8 |    └Entry                      | entry       | --                     | --              | --
| I3-8     | Description                    | description | --                     | --              | --
| I4-8     | Keyword                        | keyword     | --                     | --              | --

 'assesses', 'teaches', 'requires', 'textComplexity', 'readingLevel', 'educationalSubject', and 'educationalLevel'.

== lrmi ==

    AlignmentObject
     └alignmentType
     └educationalFramework
     └targetDescription
     └targetName
     └targetUrl

    EducationalAudience
     └educationalRole

     OLD: intendedEndUserRole
