That files will make possible: The creation of SM Descriptions
* Vocabulary recommendations


## General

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

## Life Cycle

**Status** Vocabulary Recommendations
* **draft**: According to the Oxford English Dictionary (1989), a draft is a "rough form of a writing or document" (OED).
* **final**: This value "mark[s] the last stage of a process" (OED).
* **revised**: This value refers to a learning resource that has been "corrected" or "amended" (OED).
* **unavailable**: This value is used when the learning resource is "not available" (OED). It may be useful for indicating those records not to be included in search results, or for records describing resources that are only temporarily unavailable.

**Role** Vocabulary Recommendations
* **author**: The author is an entity primarily responsible for making the content of the resource. An author can be a person, institution, group, or other entity. "The person who originates or gives existence to anything" (OED).
* **publisher**: The individual or organization responsible for making the resource available in its present form, such as a publishing house, a university department, or a corporate entity. "One who publishes or makes something public" (OED).
* **unknown**: Use this term for any named individual or organization whose contribution or role you are unsure of.
* **initiator**: The initiator is the person, institution, or funding agency responsible for originally causing the development process. If the initiator is the same entity as the author, simply list once as the author. "One who or that which initiates" (OED).
* **terminator** is the person or entity responsible for intentionally removing access to the resource. "One who or that which terminates" (OED).
* **validator** The validator is the person or entity responsible for confirming the overall integrity of the resource. "One who or that which confirms the validity of something" (OED).
* **editor** The editor is the person or entity responsible for the revision of the resource for the purposes of publication or public presentation. This role seems closest to the work currently undertaken by those responsible for digitizing and repurposing analog and other resources. Because digitizers and repurposers will be making decisions of an editorial nature (e.g., colour depth, size, sampling rates), and because the LOM provides no specific value for this role, CanCore recommends that they be listed as editors. May compile the work of multiple authors, or enforce common style and usage practices. "One who prepares the literary work of another person or number of persons for publication, by selecting, revising, and arranging the material; also, one who prepares an edition of any literary work; one who cuts and edits a film" (OED).
* **graphical designer**: The graphical designer is the specialist or entity responsible for the construction of the visual elements of a resource. Usually works with a team that includes the roles of instructional designer(s), content provider(s), etc.
* **technical implementer**: The technical implementer is the specialist or entity using specialized software or equipment in the development of a resource, or for technical support. Usually works with a team that typically includes the roles of instructional designer(s), content provider(s), etc.
* **content provider**: The content provider is a person or entity that is secondarily responsible for the content of the resource. This can be an aggregator. It can also be an original creator, the content of whose resource has been used in part in the resource or has been significantly changed in being aggregated, repurposed, or digitized. In the context of an instructional design team, the content provider may be the subject matter expert, qualified to provide information about content used in the development process.
* **technical validator** The technical validator is the person or entity responsible for confirming the technical integrity of the resource.
* **educational validator** The educational validator is the person or entity responsible for confirming the educational integrity of the resource.
* **script writer** The script writer is the person or entity responsible for the creation of a text read or performed in an audio, video, and/or interactive learning resource. Usually works with a team that includes the roles of instructional designer(s), content provider(s), etc. Use the author value if the script writer is primarily responsible for the content of the resource as a whole.
* **instructional designer**: The instructional designer is the specialist or entity responsible for applying research-based principles to the design of instruction. Usually plays a consultative role in a team that typically includes the roles of graphical designer(s), content provider(s), etc.
* **subject matter expert**: The subject matter expert is the person qualified to provide information about content used in the development process. In the context of an instructional design team, the content provider may be the subject matter expert.

(Entity: (future) It may be best to insert vCard encoding into a LOM XML record as a "CDATA section")
## Meta-Metadata

**Role** Vocabulary Recommendations
* **creator**: "One who, or that which, creates or gives origin to" (OED). A creator is the entity (person, organization, or indexing system) primarily responsible for making the content of the metadata record. A creator can be a person, institution, group, or other entity (including automated indexing systems).
* **validator**: "One who or that which confirms the validity of something" (OED). The entity that is primarily responsible for ensuring the syntactic and semantic integrity of the metadata record according to the rules and recommendations of metadata schemas and quality control mechanisms. A validator can be a person, system, institution, or other entity. If parsing software is identified, the validator is the entity responsible for the software that performs the validation.

## Technical

* **Format** Vocabulary Recommendations
* text/html
* application/pdf
* application/vnd.oasis.opendocument.text (.odt)

## Educational

**Interactivity Type** Vocabulary Recommendations
* **active**: "Existing in action, working, effective, having practical operation or results" (OED).
* **expositive**: "Tending to set forth or describe in detail; descriptive; serving to explain" (OED).
* **mixed**: "Consisting of different or dissimilar elements or qualities; not of one kind, not pure or simple; composite" (OED).

**Learning Resource Type** Vocabulary Recommendations
* **exercise**:
An exercise is "the use of or method of using; a task prescribed or performed for the sake of attaining proficiency, for training either body or mind, or as an exhibition or test of proficiency or skill" (OED).
Use for any learning resource that is associated with a planned sequence of actions that are not evaluated and not part of a simulation (e.g., critical thinking activity, brainstorming, assignment, tutorial, worksheet.) Note that some alternative or custom vocabularies may classify educational resource types as types of educational activities. In such cases, the LOM value of Exercise may be the closest equivalent value that is available for any and all values from such vocabularies.
* **simulation**:
A simulation is "the technique of imitating the behaviour of some situation or process (whether economic, military, mechanical, etc.) by means of a suitably analogous situation or apparatus" (OED).
* **questionnaire**:
A questionnaire is "a list of questions by which information is sought from a selected group, usually for statistical analysis" (OED).
* **diagram**:
A diagram is "an illustrative figure which, without representing the exact appearance of a resource, gives an outline or general scheme of it, so as to exhibit the shape and relations of its various parts; a set of lines, marks, or tracings which represent symbolically the course or results of any action or process, or the variations which characterize it" (OED).
Use figure as a preferred container term.
* **figure**:
A figure is "the image, likeness, or representation of something material or immaterial" (OED).
Use for any learning resource that consists of or contains visual representation(s) other than text, including photographs, maps, video, animations, and visual hypermedia.
* **graph**:
A graph is "a kind of symbolic diagram (used in Chemistry, Mathematics, etc.) in which a system of connections is expressed by spots or circles, some pairs of which are colligated by one or more lines" (OED).
Use figure as a preferred container term.
* **index**:
An index is "a reference list; an alphabetical list" (OED).
Use for any resource that constitutes a dataset, collection, list of links, references or pointers, or a searchable database (e.g., clearinghouse, search engine, glossary, reference). This value does not include a list of objectives or goals.
* **slide**:
A slide is "a photographic transparency for use in a slide projector" (OED). Use figure as a preferred container term.
* **table**:
A table is "an arrangement in columns and lines…as the multiplication table, tables of weights and measures, a table of logarithms, astronomical tables,
insurance tables, time-tables, etc. " (OED).
* **narrative text**:
A narrative text is "an account or narration; a history, tale, story, recital (of facts, etc.) that is a portion of the contents of a manuscript or printed book, or of a page, which constitutes the original matter, as distinct from the notes or other critical appendages" (OED).
Use for any learning resource that consists of or contains text (including hypertext, and text-based communications), except where that text is a listing (use Index) or serves an evaluative purpose (use Exam).
* **exam**:
An exam is "the process of testing, by questions oral or written, the knowledge or ability of pupils, or of candidates for office, degrees, etc." (OED).
Use for any learning resource whose primary purpose is the evaluation of the user's actions or input (e.g., assessment item, quiz).
* **experiment**:
An experiment is "an action or operation undertaken in order to discover something unknown, to test a hypothesis, or establish or illustrate some known truth" (OED).
Use Exercise as a preferred container term when the learning resource does not specifically correspond to or contain an experiment.
* **problem statement**:
A problem statement is "a written or oral communication setting forth… a difficult or puzzling question proposed for solution" (OED).
Use for any learning resource that helps define instruction (e.g., objectives, outcomes, lesson plan, problem set, syllabus, prerequisites, attractor, curriculum).
* **self-assessment**:
A self-assessment is an "assessment or evaluation of oneself, one's actions or attitudes by oneself" (OED).
Use Exam as a preferred container term.
* **lecture**:
A lecture is "a discourse given before an audience upon a given subject, usually for the purpose of instruction" (OED).
Use the value narrative text instead of lecture if the lecture is in textual form.
Use for any audio or sound recording.

**Interactivity Level** Vocabulary Recommendations
(Examples for different situations)
* for Interactivity Type: Active:
  * **Very Low**: Test questions formatted for printing.
  * **Low**: Links provided with instructions for their exploration.
  * **Medium**: Online multiplechoice exercise providing feedback.
  * **High**: Dissection simulation with pre- and post-tests.
  * **Very High**: Immersive simulation for completing prescribed series of steps.
* for Interactivity Type: Expositive:
  * **Very Low**: Essay formatted for printing.
  * **Low**: Video clip with play, pause, and replay controls.
  * **Medium**: Hypertext in which readers choose ending.
  * **High**: Dissection simulation without evaluation components.
  * **Very High**: Immersive environment for exploring remote location.

**Intended End User Role** Vocabulary Recommendations
* **teacher**: A teacher is "one who or that which teaches or instructs; an instructor" (OED).
* **author**: An author is "the person who originates or gives existence to anything" (OED).
* **learner**: A learner is "one who learns or receives instruction" (OED).
* **manager**: A manager is "a person who organizes, directs, or plots something; a person who regulates or deploys resources" (OED). Note that manager can be considered as a broad equivalent for more specific values not included in this listing, such as parent, guardian, or supervisor.

**Context** Vocabulary Recommendations
* **school**: A school is "an establishment in which boys or girls, or both, receive instruction" (OED).
* **higher education** Higher education refers to "education at universities or similar educational establishments, especially to degree level" (OCED).
* **training**: Training refers to "systematic instruction and exercise in some art, profession, or occupation, with a view to proficiency in it" (OED).

## Rights

**Cost** Vocabulary Recommendations
* **Yes**/**No**: If the use of the content requires payment or not.

**Copyright and Other Restrictions** Vocabulary Recommendations
* **Yes, No (automatic)**: Whether copyright or other restrictions apply to the use of this learning object.

**Description** Vocabulary Recommendations
* **C**: This license forbid others distribute, remix, tweak, and build upon your work, without the consent of the author. 
* **CC-BY**: This license lets others distribute, remix, tweak, and build upon your work, even commercially, as long as they credit you for the original creation. 
* **CC-BY-SA**: This license lets others remix, tweak, and build upon your work even for commercial purposes, as long as they credit you and license their new creations under the identical terms.
* **CC-BY-NC**: This license lets others remix, tweak, and build upon your work non-commercially, and although their new works must also acknowledge you and be non-commercial, they don’t have to license their derivative works on the same terms. 
* **CC-BY-NC-SA**: This license lets others remix, tweak, and build upon your work non-commercially, as long as they credit you and license their new creations under the identical terms. 
* **CC-BY-ND**: This license lets others reuse the work for any purpose, including commercially; however, it cannot be shared with others in adapted form, and credit must be provided to you. 
* **CC-BY-NC-ND**: This license is the most restrictive of our six main licenses, only allowing others to download your works and share them with others as long as they credit you, but they can’t change them in any way or use them commercially. 

## Relation

**Kind** Vocabulary Recommendations
* **isversionof**: The described resource is a version, edition, or adaptation of the referenced resource. Changes in version imply substantive changes in content rather than differences in format.
* **hasversion**: The described resource has a version, edition, or adaptation—namely, the referenced resource.
* **isrequiredby**: The described resource is required by the referenced resource, either physically or logically.
* **requires**: The described resource requires the referenced resource to support its function, delivery, or coherence of content.
* **ispartof**: The described resource is a physical or logical part of the referenced resource.
* **haspart**: The described resource includes the referenced resource either physically or logically.
* **isreferencedby**: The described resource is referenced, cited, or otherwise pointed to by the referenced resource.
* **references**:  The described resource references, cites, or otherwise points to the referenced resource.
* **isformatof**: The described resource is the same intellectual content of the referenced resource, but presented in another format.
* **hasformat**: The described resource pre-existed the referenced resource, which is essentially the same intellectual content presented in another format.
* **isbasedon**: The described resource is derived, in whole or in part, from the referenced resource. (Use this term for any types of revisions, corrections, changes, etc., that are not adequately covered by isversionof or isformatof.)
* **isbasisfor**: The referenced resource is derived, in whole or in part, from the described resource. (Use this term for any types of revisions, corrections, changes, etc., that are not adequately covered by hasversion or hasformat.)

## Annotation

## Classification
This category describes where this learning object falls within a particular classification system.

**Purpose** Vocabulary Recommendations
* **discipline**: "A branch of instruction or education; a department of learning or knowledge; a science or art in its educational aspect" (OED). This purpose can be used to classify a resource according to its use by disciplinary departments, faculties, or units in an organization. If this classification purpose is selected, the taxon or classification system employed should be clearly identified using 9.2.1:Source.
Note that CanCore recommends and provides guidance for the use of a simplified version of the Dewey Decimal Classification (DDC) system as a systematic subject description solution. See below, 9.2.1:Source.
* **idea**: "Any product of mental apprehension or activity, existing in the mind as an object of knowledge or thought; an item of knowledge or belief; a thought, conception, notion; a way of thinking" (OED). This purpose can be used to classify resources within a particular discipline, possibly using a taxonomic system particular to that discipline (e.g., ERIC in education, MESH in medicine). If this classification purpose is selected, the taxon or classification system employed should be clearly identified using 9.2.1:Source.
Note that the classification purpose indicated by this term is associated with "subject classification" in the LOM (9:Classification = DC.Subject when 9.1:Purpose = discipline or idea, according to the DC crosswalk provided in the LOM).
* **prerequisite**: "That which is required beforehand; a condition previously necessary" (OED).
* **educational objective**: "The systematic instruction, schooling or training given to the young in preparation for the work of life; by extension, similar instruction or training obtained in adult age" (OED; definition for "education"). "Of or pertaining to the object or end as the cause of action” (OED; definition for "objective").
* **accessibility restrictions**: "The quality of being accessible, or of admitting approach" (OED; definition for "accessibility"). "A limitation imposed upon a person or thing; a condition or regulation of this nature" (OED; definition for restriction).
Note that in LOM communities, this term is frequently associated with the accommodation of users with special needs or disabilities
* **educational level**: "The systematic instruction, schooling or training given to the young in preparation for the work of life; by extension, similar instruction or training obtained in adult age" (OED; definition for "education"). "A position (on a real or imaginary scale) in respect of amount, intensity, extent, or the like; the relative amount or intensity of any property, attribute, or activity" (OED; definition for "level").
* **skill level**: "An ability to perform a function, acquired or learnt with practice" (OED; see also the definition of "level" provided under "educational level," above.)
* **security level**: "Something which secures or makes safe; a protection, guard, defence" (OED; see also the definition of "level" provided under "educational level," above.)
Note that this term may be used for describing the user permissions or level of access associated with a particular learning resource.
* **competency**: "Sufficiency of qualification; capacity to deal adequately with a subject" (OED).
