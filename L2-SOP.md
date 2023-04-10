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
* 	ensure adherence to WHO clinical, public health and data use guidelines, and facilitate consistency of the health content that is used to inform the development of a person-centred digital tracking and decision-support (DTDS) system; 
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
 * 	Use: Review content in DAK for authentic representation of clinical content from the guidelines
* 	L3 Implementors
 * 	Use: Implement the DAK in machine-readable format code
*	Country Teams to adapt
 *	Use: Adapt and localize the content as per country program policies

The content therefore should keep these audiences in mind and ensure that all the data element labels, decision logic and business processes represented in the DAK offer:
* 	Easy readability for humans
* 	Distinct clarity in outputs expected, including thoughts/annotations for times where there could be overlaps
* 	Annotations for country teams and implementation teams that can help with interpretation of guidance wherever applicable
 
