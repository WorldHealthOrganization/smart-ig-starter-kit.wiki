To submit feedback on this page please fill out the [SMART Guidelines Feedback Form](https://forms.office.com/pages/responsepage.aspx?id=t8AQ9iS9OUuBCz3CgK-1kDK14mIQysZHtKsdAUxncUdUNlFRVkFCQUVGNDlZUEdWM1pNTFdXODlRNS4u)

# Overview of this SOP

The standard operating procedure (SOP) is intended to guide Business Analysts, Vendors, Consultants engaged by WHO through the process of creating a Digital Adaptation Kit (DAK) for specific health programme areas. This document aims to set consistencies and alignment in the development process so that all DAKs are consistent in outputs.

# Why is a DAK needed?
* Evidence-based recommendations, such as those featured in WHO guidelines are often only available in a narrative format.
* Trying to adopt the guidelines within digital systems often results in
  * a resource-intensive process to elaborate the guidelines into specifications needed for digital systems
  * Subjective interpretation for implementers and software vendors, which can lead to inconsistencies
  * Inability to verify the content within these systems, potentially leading to adverse health outcomes and other unintended effects

# Overview of a DAK
DAKs are operational, software-neutral, standardized documentation that distil clinical, public health and data use guidance into a format that can be transparently incorporated into digital systems.
Information detailed in the DAKs reflect generic workflow processes, data and decision-support algorithms, as derived from specific health interventions and WHO guidelines for specific health areas. The outputs of the DAKs are intentionally generic and need to be contextualized to local policies and requirements. 

# Objective of creating a DAK
A DAK transforms narrative WHO recommendations for health domains  in the digital form such that it 
* 	provides a common language across various audiences
* 	ensure a common understanding of the appropriate health information content within a defined health programme area, as a mechanism to catalyse the effective use of these digital systems
* 	ensure adherence to WHO clinical, public health and data use guidelines, and facilitate consistency of the health content that is used to inform the development of a person-centred point of service system (PCPOSS); 
*	enable both health programme leads and digital health teams (including software developers) to have a joint understanding of the health content within the digital system, with a transparent mechanism to review the validity and accuracy of the health content; and 
*	provide a starting point of the core data elements and decision-support logic that should be included within DTDS systems for specific health domains

# The Do’s and Don’ts of a DAK
While creating a DAK, make sure to focus on  transcribing health and data content that is available in WHO guidelines into various components. 

Therefore, the DAK should
* 	Include content that is explicitly mentioned in the WHO guidelines (L1 of SMART Guidelines)
* 	Include content that is needed for indicator reporting
* 	Include content that is meant to be evaluated for compliance
* 	Focus on primary health care settings as the use case
* 	Focus on generic components applicable to 80% of the contexts across various countries

The DAK should not 
* 	Try to be a comprehensive software solution  
* 	Review other tools in the market for exhaustiveness of solution
* 	Add additional clinical content that’s not in the L1 guidance
* 	Prescribe user interfaces or data capturing workflows unless specified in the L1 guidance
* 	Include content that are country specific and not applicable across contexts

Uses of the DAK
   
![image](https://user-images.githubusercontent.com/38657562/230861530-fe16bd9a-e6a0-4170-a278-323c3c7b3a03.png)

The DAK content will cater to the following audiences:
* 	Technical Subject Matter Experts
 	* Use: Review content in DAK for authentic representation of clinical content from the guidelines
* 	L3 Implementors
 	* Use: Implement the DAK in machine-readable format code
*	Country Teams to adapt
	* Use: Adapt and localize the content as per country program policies

The content therefore should keep these audiences in mind and ensure that all the data element labels, decision logic and business processes represented in the DAK offer:
* 	Easy readability for humans
* 	Distinct clarity in outputs expected, including thoughts/annotations for times when there could be overlaps
* 	Annotations for country teams and implementation teams that can help with the interpretation of guidance wherever applicable

# Authoring a DAK
The authoring of a digital adaptation kit should follow a structured step-by-step process. 
 
![image](https://user-images.githubusercontent.com/38657562/230868955-4b81a289-af6f-4342-9285-0c345143dfa6.png)

## Plan
A proper planning phase is essential to the successful delivery of the DAK. 

Key activities in this phase:
*	Gather and review source documents
       *	It is important to note that the DAKs are not built based on a single guideline document but on a multitude of guidelines and guidance documents that have been published by WHO. For example, the ANC DAK was created not only based on the WHO ANC Guidelines but also on 8 other guidance documents issued by WHO.
*	Engage key stakeholders and stewards of the guidelines
       *	In order to ensure an accurate and comprehensive interpretation of the guidelines, it will be important to ensure that the authors of the source documents or the domain experts of a specific health area are actively engaged, if not leading, in the collaborative development of these DAKs.
*	Define clear roles and responsibilities with the stakeholders
*	Define the timeline for each phase of the DAK development
*	Include key milestone dates
*	Include review points with the PDH team
*	Define a meeting cadence with the technical SMEs (Subject Matter Experts)
*	Define a format for consultations that work with the SMEs
	*	Workshops
	*	In-person country visits 
	*	Any other
*	Prepare and submit the planning clearance form (see Publish a DAK section for additional information)
*	Prepare for the next phase
	*	Review existing L1 clinical recommendations and guidelines
	*	Create a document repository to store all DAK-related files
	*	Create a folder on the SharePoint site for [DAKs](https://worldhealthorg.sharepoint.com/sites/DigitalAcceleratorKits/Shared%20Documents/Forms/AllItems.aspx), the folder should be named as per the following notation: “health programme area name” + “DAK”
		*	Under the health programme area DAK repository, create a "Draft DAK" folder to store all draft DAK files
		*	**Clone** the DAK templates from the [templates folder](https://worldhealthorg.sharepoint.com/:f:/r/sites/DigitalAcceleratorKits/Shared%20Documents/General/Templates%20and%20documentation/Templates/DAK%20Templates%20-%20For%20use%20by%20technical%20teams?csf=1&web=1&e=fdw69Y) into your Draft DAK folder
**		*	Do not edit the templates in the source folder, only copy the template into your draft DAK folder**
*	Create a list of questions, doubts, and items to discuss with the SMEs
*	Create visual aids to go through workshops
*	Create an agenda for the consultation meetings
*	Setup meetings for the consultations

## Prefill DAK templates
Review the L1 clinical recommendations and prefill DAK components to the extent possible before meeting the SMEs for requirement-gathering consultations. This step ensures more efficient use of time with SMEs during the consultations and helps draft a detailed, specific questionnaire to review in the sessions.

## Gather Requirements
Conduct consultations and workshops with technical teams to gather the requirements in detail. Follow the step-by-step approach outlined below to streamline the process.
![image](https://user-images.githubusercontent.com/38657562/230875719-a8a29f02-9d17-4f9e-911b-7276b9d90f6b.png)

 
*	During the consultations, keep the focus strictly around clinical recommendations in L1 guidance and primary care settings
*	Identify personas, user scenarios and key business processes as the first set of components in the DAK
	*	This will define the scope for the rest of the consultations and defining rest of the components
*	In most cases, the DAK is developed in consultation with the technical SMEs from the health programme area, at such times conduct ground-truthing exercises as appropriate
	*	Oftentimes it is hard to create useful documents the global or national level due to the nature of being far from the actual work happening on the ground. It can be useful to conduct interviews and observations based on human-centered design methods in a series of multiple countries and contexts to understand the ‘80%’ commonality across all of those settings. This will help inform you on what the ‘80%’ of your DAK should consist of.
	*	However, take utmost care to not include country specific uses into the DAK directly without distilling it out or generalizing it

## Analyze
Dedicate a phase to assimilate notes gathered, analyze, and conceptualize the DAK and its components. Create a sketch of all the DAK components and review if all the dots connect or if there are gaps. Optionally, creating a [concept map](https://miro.com/concept-map/) can help put ideas together. 

Some items to review at this stage:
*	Do the personas identified connect with the personas identified in other components of the DAK, for example, in the business processes, in functional requirements?
*	Is the same persona referred to with different naming conventions at different places (e.g. "Health Worker" and "Health Care Worker" used in different components)?
*	Do the business processes contain any specific activities that are too specific and may not hold true across various countries?
*	Are there any decision support tables that rely on 10+ inputs? Is it possible to split the decision-support table into separate decision-support tables?
*	Are the components defined as software neutral and do not assume any specific software or device?

Review the gaps and identify if there are any key changes to make. If some concepts could be approached in multiple ways – define the alternatives and review the pros and cons.

**Review step:** Slot time with the DHI/PDH team at this step to review key decisions and general alignment with DAK conventions. 

## Draft DAK
Draft the DAK and all its components incorporating all the information from the previous stages. 

## Test
Once the DAK is drafted, do a self-review and quality assurance testing of the draft to fix any gaps, issues and misses.
Checklist of items to review:
*	The correct template versions were used
*	Any required cells in the data dictionary/decision support/indicators or any other templates are not left blank
*	References are marked at each relevant point
*	Data is deduplicated and no redundancies are present
*	All components have sufficient annotations and remarks that explain how the elements are to be interpreted/adapted/implemented
*	Notations for process IDs, activity IDs, label names are followed correctly and consistently

## Optimize
Review the DAK to check if there is room for refactoring and optimizing some components, or if there is an easier way to represent certain concepts.
*	Review the decision support table to see if the rules could be refactored or condensed
*	Review the data dictionary, for example, check if all the data elements of type "Boolean" are necessary. Could we group "Booleans" as "List" data elements?
*	Review the business processes, for example, check if some activities are repeating. Could we groups those activities and create a sub-process or a new business process referenced from the main flow? 

## Review with SMEs and DHI/PDH
As with many documents, the digital accelerator kits will need to go through a series of reviews and be curated in an iterative manner to ensure buy in of all key stakeholders and accuracy in the development of each individual DAK component.
Once the DAK is drafted, consult the SMEs for a review of clinical content for each component of the DAK. Parallelly, also set review times with DHI/PDH team to review the DAK for any optimization or standardization. 

## Incorporate Feedback
Incorporate feedback received from the technical teams and go through the drafting, testing, optimize and review steps again.

## Publish DAK
In order to be published, the DAK will need to go through the clearance process. The [WHO Press Intranet site](https://intranet.who.int/homes/whp/publishingwho/index.shtml) outlines the different steps involved in publishing and links to the policies that apply during those steps. The clearance procedures for publications are described in [Information Note 8/2020](https://intranet.who.int/asp/datacol/answer_upload.asp?survey_id=5797&view_id=8605&question_id=102005&answer_id=240071&respondent_id=543049). This page provides links to the different planning clearance forms and the memoranda and supporting documentation that should be used at each stage of the publishing process.  

For clearance purposes, there are four different publication types: WHO guidelines, Normative and standard-setting publications that are not guidelines, Other WHO publications and External publications.  Normative and standard-setting products that are not guidelines include global strategies, implementation tools and guidance, data collection guidance or methods, standards and thresholds, and derivative products (derived from a guideline or other normative and standard-setting product). **Digital adaptation kits fall under the “Normative and standard-setting publications that are not guidelines.”**

Please note that different forms exist for different publication types.** In this document, we will only review the clearance process and forms for Normative and standard-setting publications that are not guidelines publication type. **For all other publication types, please refer to the [WHO Press Intranet site](https://intranet.who.int/homes/whp/publishingwho/index.shtml) and [Information Note 8/2020](https://intranet.who.int/asp/datacol/answer_upload.asp?survey_id=5797&view_id=8605&question_id=102005&answer_id=240071&respondent_id=543049) for additional information.

Figure X depicts the step-by-step process to obtain clearance for the publication of a DAK (which falls under normative and standard-setting publications that are not guidelines publication)

![image](https://user-images.githubusercontent.com/38657562/230876254-12e7018d-26d1-4098-9420-1202ca6d07c7.png)

# Overview of Templates
The Digital Adaptation Kit (DAK) consists of 6 documents, with Excel spreadsheet web annexes that cover 5 of the 8 key components of a DAK: 

| **File**                                                       | **Format**                                         |
|----------------------------------------------------------------|----------------------------------------------------|
|     The Digital Adaptation Kit template document               |     Written in Word document, published in PDF     |
|     Web annex A: Core data dictionary                          |     Excel spreadsheet                              |
|     Web annex B: Decision-support logic                        |     Excel spreadsheet                              |
|     Web annex C: Indicators and performance metrics            |     Excel spreadsheet                              |
|     Web annex D. Functional and non-functional requirements    |     Excel spreadsheet                              |            

The **Word document** is the template for the “main” DAK document. The narrative text can and should be changed as needed for each specific health domain. However, highlighted throughout the document are places that health domain specificity should be added. 
The components: Health interventions and recommendations, generic personas, user scenarios and other narrative components are directly edited and drafted within this document.

The business processes diagrams can be generated in Microsoft Visio, [Camunda Modeler](https://camunda.com/platform/modeler/), [draw.io](https://app.diagrams.net/) or any other tool that is appropriate for creating BPMN (business process model and notation) diagrams. The diagrams should be included in the main DAK document as an image file. Additionally, a link to the repository where the BPMN files of the business processes are stored (such as a GitHub repository) can be also included in the document. In this way anyone wanting to reuse/modify/adapt the business processes based on local needs and context can easily do that.

For the data dictionary, decision support logic, indicators and performance metrics, functional and non-functional requirements it is recommended that they are finalized in the Excel spreadsheet first before copying them over into this “main” DAK document.

# Component-level guidelines
## 1. Health interventions and recommendations

Description | Purpose | Outputs
-- | -- | --
Overview of the health interventions and WHO recommendations included within this digital adaptation kit (DAK). DAKs are meant to be a repackaging and integration of WHO guidelines and guidance documents in a particular health domain. The list of health interventions is drawn from the universal health coverage (UHC) menu of interventions compiled by WHO (15). | Setting the stage – To   understand how this DAK would be applied to a digital tracking and   decision-support system in the context of specific health programmes and interventions | **1.1 List of related health interventions** based on WHO’s UHC essential interventions <br/> **1.2 List of related WHO recommendations** based on guidelines and guidance documents

Guidance for 1.1 (List of related health interventions)
* 	Insert a bulleted list of relevant interventions for the health domain in the DAK based on the UHC compendium of interventions

Guidance for 1.2 (List of WHO recommendations)
*	Insert all WHO guidelines and guidance documents used to inform the DAK. Provide a thumbnail and link to the original document. Add rows as necessary

## 2. Personas

Description | Purpose | Outputs
-- | -- | --
Depiction of the end-users, supervisors and related stakeholders who would be interacting with the digital system or involved in the care pathway.  	|Contextualization – To understand the wants, needs and constraints of the end-users|2.1 Description, competencies and essential interventions performed by **targeted personas** <br/>2.2 Description, competencies and essential interventions performed by **related personas**

Guidance
*	A “persona” is a generic depiction of a relevant stakeholder, or “end-user” of the system. 
*	As the specific roles, demographic profiles, challenges and motivations, would vary greatly depending on the context and setting, “generic” versions of a “user persona” should be included in the DAK. Thus, “generic personas” for any health area should reflect WHO task shifting guidelines, national health workforce guidelines, and general commonalities found across multiple settings
*	Ensure that names of the personas identified, and their abbreviations (if any) are consistently used throughout the document
*	**Key personas** are the main actors operating in care settings that are able to provide the required essential interventions for the specific health domain care delivery. 
*	**Related personas** are other cadres and personas within the context of the specific health domain services. However, these personas are not identified as the central personas for the data and decision-support content detailed in the DAK.
	*	For example: The data entry clerk is often listed as a related persona who is participating in health care services delivery but is not a main actor capable to provide required interventions.
*	Always include ISCO codes from the [international classification of health workers](https://cdn.who.int/media/docs/default-source/health-workforce/dek/classifying-health-workers.pdf?sfvrsn=7b7a472d_3&download=true)
*	Personas maybe identified/detailed in the following ways:
	*	Through L1 guidelines which refer to specific personas
	*	Through Requirement gathering workshops which help identify personas participating in certain workflows
	*	Through in person interviews at facilities
*	In the case when interviews at facilities on ground are conducted, take care to distill various interviews and generalize them into generic personas that could apply across countries. DAKs should not include country specific personas.
	*	For example, if you’ve interviewed nurse midwives in two countries, a “generic persona” for a nurse midwife would be a combination of the commonalities between those two nurse-midwives
*	Context-specific “user personas” can be added as an additional annex

## 3. User Scenarios

Description | Purpose | Outputs
-- | -- | --
Narratives that describe how the different personas may interact with each other. The user scenarios are only illustrative and are intended to give an idea of a typical workflow.|**Contextualization** – To understand how the system would be used, and how it would fit into existing workflows|**3.n Example narratives** of how the targeted personas may interact with each other during a workflow <br/>**3.n+1 Interpretations** of user scenarios on how they guide the development of data elements, decision support, and functional requirements 

Guidance
*	User Scenarios are a narrative description of how the end user would interact with the digital system.
*	User scenarios use a storytelling approach that helps readers better understand how the system will be used and how it would fit into existing workflows.
*	Illustrate 3 to 4 user scenarios in the DAK that describe typical interactions that one would expect to happen in the specific health programme area.
*	In some cases, it could be helpful to include scenarios which are intricate in terms of guidelines, so that the reader better understands how the system will be used in those settings.
*	It is not mandatory to include scenarios about common workflows like registration etc. in the DAK. If the L1 recommendations and guidelines for the health area being worked on in the DAK do not require anything unique from the registration, then it can be skipped.
*	Every user scenario must include:
	*	Personas involved based on the Generic Personas component 
	*	Narrative description of who and how a digital system would be used  
	*	Details on what kind of data is collected and decisions are made 
	*	Reflect the workflows that will be further elaborated on in Component 3: Business processes and workflows
*	While writing the user scenarios, highlight in **yellow** key data elements that need to be recorded and/or calculated. Highlight in **blue** is some decision-support logic that can be automated in the system. Highlight in **green** some key functional and non-functional requirements that should be included in the system.

## 4. Business processes and workflows

Description | Purpose | Outputs
-- | -- | --
A business process is a set of related activities or tasks performed together to achieve the objectives of the health programme area, such as registration, counselling, referrals (1,16). Workflows are a visual representation of the progression of activities (tasks, decision points, interactions) that are performed within the business process (1,16). |**Contextualization and system design** – To understand how the digital system would fit into existing workflows and how best to design the system for that purpose|**4.1 Overview matrix** presenting the key processes in family planning <br/> **4.n Workflows** for identified business processes with annotations 

Guidance
*	The business process and workflow should follow the BPMN standard
*	Use [cawemo](https://cawemo.com/) to create the business process diagrams
	*	Save them in the DAK folder on SharePoint exported as a ‘.bpmn’ file and 
	*	Include them in the DAK main document as an image
*	Ideally before getting into specific workflows, you have defined the overview of all business processes in scope and put them in the overview of business processes table in the following format:

No. | Process   name | Process ID | Personas | Objectives | Task set
-- | -- | -- | -- | -- | --
[Alphabets series from A, B, C   so on and so forth..] | Title | ID used to reference this process throughout the DAK    [This will be important for referencing the other components like data   elements and decision logic. It is simply the “abbreviated health domain.#”   For example, “ANC.B” refers to the “Routine ANC Contact” process.] | Individuals interacting to complete the process    [Which groups of people or key functions and roles are involved in   completing the process?  E.g. Nurse, Head Nurse, Community Health   Worker, District Health Office, Client          Note: These are the groups that should be reflected in each swim lane   of your workflow diagram] | A concrete statement describing what the process seeks to achieve    [What is the purpose of this process? A short description of the   process can be detailed here as well.] | The general set of activities performed within the process    [What are the key tasks, aligned with the health worker cadres’ roles   and responsibilities that are involved in this business process? What   activity triggers the start of this process? When does this process end?]

*	Once all workflows are identified, start going through each workflow one by one to do the following:
	*	Define the start and end point for each workflow
	*	Define the workflow
		*		For each workflow defined then derive the data elements needed, and the decision support needed
*	Getting consensus on workflows can get challenging and some tips here might help:
	*	The workflow should be high level enough to stay valid at a global context and a one that allows for country contextualization. Do not include low level details where the processes might not necessarily stay true across countries
	*	If the guidelines are not recently updated and the technical team has ideas that are forward looking for the system, go for future state of the systems along with sign off on the same with technical teams

## 5. Data Dictionary
Description | Purpose | Outputs
-- | -- | --
Data elements required throughout the different points of the workflow.These data elements are mapped to the International Classification of Diseases version 11 (ICD-11) codes and other established concept mapping standards to ensure the data dictionary is compatible with other digital systems |**System design and interoperability** – To know which data elements need to be logged and how they map to other standard terminologies (e.g. ICD, Systematized Nomenclature of Medicine [SNOMED]) for interoperability with other standards-based systems |*5.1 List of core data elements* <br/>*5.2 List of calculated data elements* <br/> *5.3 Additional considerations* for adapting data dictionary <br/>Link to data dictionary with detailed data specifications in spreadsheet format (Web Annex A) 

Guidance
*	Only data that needs to be persisted for reporting, auditing, aggregation and exchange should be captured in the data dictionary. Any data element that is needed for secondary calculation that doesn't have an explicit need to persist, report, audit, aggregate or exchange should not be captured in the data dictionary (e.g. Data elements that are needed for the user interface (UI) of the reference application to be more user friendly should not be captured)
*	For calculated fields, where data can be updated real time (such as Age) or where data is not dynamic (such as Age as of visit date), please denote that in the data element description (column D) and calculation fields (column I). Please see row 13 and row 14 in Health abbr.A. Registration tab for examples.
*	The following information is required for each data element: activity ID, data element ID, data element label, description and definition, data type and coding
*	The following information is optional based on the type of data element: input option, quantity sub-type, calculation, validation condition, required, conditionality, linkages to decision support table, linkages to aggregate indicators, annotations, 
*	Notations for some of the required information include:
	*	**Activity ID:** "Process ID""activity number"."activity name"
	*	**Data Element ID:** "Process ID""activity number".“DE”“Running number”
	*	**Explain Conditionality:** "Required if input in" "Data Element ID" "Data element label" "is true"


## 6. Decision support and logic
Description | Purpose | Outputs
-- | -- | --
Decision-support logic and algorithms to support appropriate service delivery in accordance with WHO clinical, public health and data use guidelines. |**System design and adherence to recommended clinical practice** – To know what underlying logic needs to be coded into the system  |*6.1 List of decisions that need to be made throughout the encounter <br/> Link to decision-support tables in a spreadsheet format with inputs, outputs and triggers for each decision-support logic (Web Annex B) 

Guidance
*	The decision support and logic table should strictly follow the normative contents of the [DMN standard](https://www.omg.org/spec/DMN/1.4/Beta1/PDF)
*	While starting the decision table, please make sure to choose a hit policy indicator. The hit policy specifies what the result of the decision is in cases of overlapping rules.
*	Notations for some of the required information include:
	*	**Decision ID:** “Process ID” “activity number”.”DT”
	*	**Trigger:** “Process ID” “activity number” “activity name”
	*	**Rule ID:** “Process ID” “activity number”.”DT”.”Rule number”

## 7. Scheduling logic
Description | Purpose | Outputs
-- | -- | --
Scheduling logic and algorithms to support appropriate reminders and alerts in accordance with WHO clinical, public health and data use guidelines.|**System design and adherence to recommended clinical practice** – To know what underlying logic needs to be coded into the system  |*7.1 List of scheduling logic*<br/> Link to Scheduling logic for services in spreadsheet format (Web Annex E) 

## 8. Indicators
Description | Purpose | Outputs
-- | -- | --
Core set of indicators that need to be aggregated for decision-making, performance metrics, and subnational and national reporting. These indicators and metrics are based on data that can feasibly be captured from a routine digital system, rather than survey-based tools. |**System design and adherence to recommended health monitoring practices** – To know what calculations and secondary data use are needed for the system, based on the principle of “collect once, use many” (9)  |**8.1 Indicators table** with numerator and denominator of data elements for calculation, along with appropriate disaggregation (Web Annex C) 

Guidance
*	The following information is required for each indicator: indicator ID, indicator name, definition, numeration definition, numerator computation, denominator definition and denominator computation
*	The following information is optional for indicator (based on the indicator type): disaggregations and references

## 9. Functional and non-functional requirements
Description | Purpose | Outputs
-- | -- | --
List of core functions and capabilities the system must have to meet the end-users’ needs and achieve tasks within the business process.|**System design** – To know what the system should be able to do |**9.1 Table of functional requirements** <br/> **9.2 Table of and non-functional requirements** with the intended end-user of each requirement, as well as why that user needs that functionality in the system (Web Annex D) 

Guidance
*	Functional and non-functional requirements should be restricted to what the requirements are coming from the L1 recommendations in terms of the health and data content and decision support logic
*	Any other best practice requirements that are nice to have in terms of user-friendliness or cybersecurity can be shared as examples of requirements in a separate table which is not to be included in the compliance checks in the digital clearinghouse

# FAQs
## General
## Health interventions and recommendations
## User scenarios
## Personas
## Business processes and workflows
*	How much detail is too much detail?
	*	The business process workflow should capture 80% of the scenario leaving out 20% for country adaptations
	*	The level of detail should be tied to the necessity of detail in WHO recommendations
	*	If the level of detail included in the workflow becomes applicable in one country context but not relevant in another – then probably simplification of the workflow and generalizing the workflow is needed


## Data dictionary
*	Which data elements are grayed out in the data dictionary?
*	Is there any naming convention for data element labels?
## Decision support and logic
*	Can rows with the same input entry be merged?
	*	Yes, rows with same input entry can be merged as per below criteria
 
![image](https://user-images.githubusercontent.com/38657562/231397003-2b455e41-357f-45f7-a7a6-cff3cf77e935.png)

*	Can rows with same output entry be merged? 
	*	No, DMN Standard does not allow for rows with same output entries to be merged
*	How to introduce decisions like “compelling reason” in the decision support table?
	
## Indicators
## Functional and non-functional requirements
*	Are interoperability requirements functional requirements or nonfunctional requirements?
	

# Library of commonly used components
## Key Personas

**Occupational   title** | **Description **| **Different names** | **ISCO code (21)**
-- | -- | -- | --
Auxiliary nurse midwife (ANM) | ANMs assist in the provision of maternal and newborn health care, particularly during childbirth but also in the prenatal and postpartum periods. ANMs have   some training in secondary school and a period of on-the-job training may be included, sometimes formalized in apprenticeships. Like an auxiliary nurse,   an auxiliary nurse midwife has basic nursing skills but no training in nursing decision-making. They possess some competencies in midwifery but are not fully qualified as midwives (22). | Auxiliary midwife (e.g. Bidan in Indonesia) | 3221   (Nursing associate professional)<br/>3222   (Midwifery associate professional) Midwife | A   person who has been assessed and registered by a state midwifery regulatory authority or similar regulatory authority. They offer care to childbearing women during pregnancy, labour and birth, and during the postpartum period.   They also care for the newborn and assist the mother with breastfeeding.   Their education lasts three, four or more years in nursing school, and it leads to a university or postgraduate university degree, or the equivalent. A   registered midwife has the full range of midwifery skills (22). | Registered   midwife, midwife, community midwife, nurse-midwife | 2222   (Midwifery professional)
Nurse | A   graduate who has been legally authorized (registered) to practise after examination by a state board of nurse examiners or similar regulatory authority. Education includes three, four or more years in nursing school,   and it leads to a university or postgraduate university degree, or the equivalent. A registered nurse has the full range of nursing skills (20). | Registered   nurse, nurse practitioner, clinical nurse specialist, advance practice nurse,   practice nurse, licensed nurse, diploma nurse, BS nurse, nurse clinician | 2221   (Nursing professional)

## Related Personas

**Name **| **Description **| **Different names   (if relevant)** | **ISCO code     (if relevant) (21)**
-- | -- | -- | --
Client | A   man or woman who intends to receive family planning services from the targeted health worker personas. A client who is under 19 years of age is considered to be an adolescent. | Family   planning client | N/A
Lay health worker | Any health worker who performs functions related to health-care delivery, was trained in some way in the context of the intervention but has received no   formal professional or paraprofessional certificate or tertiary education degree (22). | Community   health volunteer, village health worker, treatment supporter, promotors, etc. | 3259   (Health associate professionals not elsewhere classified)
Community   health worker | Community health workers provide health education, referral and follow-up; case management and basic preventive health care; and home visiting services to specific communities. They provide support and assistance to clients seeking family planning and their families in navigating the health and social services system (20). | Health   extension worker | 3253   (Community health workers)
Pharmacist | Often encountered at a retail outlet (e.g. a pharmacy, “chemist” or drug store), a   pharmacist stores, preserves, compounds and dispenses medicinal products,   including contraception. They counsel on the proper use and adverse effects of contraception following prescriptions issued by medical doctors and other healthcare professionals. Depending on the country policy, prescriptions for contraceptives might not be required and pharmacists are able to dispense contraceptives directly to the client. | Chemist,   clinical pharmacist, community pharmacist, hospital pharmacist, retail pharmacist,   dispensing chemist | 2262   (Pharmacists) Physician | A   legally qualified and licensed practitioner of medicine, concerned with maintaining or restoring human health through the study, diagnosis and treatment of disease and injury, through the science of medicine and the applied practice of that science. A medical doctor requires training in medical school. Depending on the jurisdiction and on the university providing the training, these may be either undergraduate-entry or graduate-entry courses. Gaining a basic medical degree may take from five to nine years,   depending on the jurisdiction and the university providing the training. | Family   doctor, general practitioner, medical doctor, specialist doctor (e.g.   gynaecologist, obstetrician), non-specialist doctor | 2211   (Generalist medical practitioners)<br/>2212   (Specialist medical practitioner)
Laboratory   technician | A   person who performs clinical tests on specimens of bodily fluids and tissues in order to get information about the health of a patient or cause of death.   They use approved assays (phenotypic culture based, line-probe assays, etc.)    and operate equipment such as microscopes, PCR machines and flame photometers for analysis of biological material including sputum, stool,   blood, urine, pleural fluid, cerebrospinal fluid and respiratory samples.   This category includes occupations for which competent performance usually requires formal training in biomedical science, medical technology or a   related field. | Medical   laboratory technician, pathology laboratory technician, medical laboratory   assistant, pathology technician, laboratory personnel,   laboratory worker | 3212   (Medical and Pathology Laboratory Technicians)

## Business processes and workflows

Registration<br/>
Referral<br/>
Reporting and Aggregation<br/>

# Abbreviations
SME subject matter expert<br/>
DAK digital adaptation kit<br/>

# References
15. UHC compendium: repository of interventions for universal health coverage. Geneva: World Health Organization; 2020 (https://www.who.int/universal-health-coverage/compendium/interventions-by-programme-area, accessed 17 December 2020).

