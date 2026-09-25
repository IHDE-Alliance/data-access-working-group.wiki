## Overview 

The IHDEA Data Access [Working Group](https://ihdea.net/groups.html) focuses on improving how Heliophysics data is accessed, shared, and standardized across the global community.

This includes advancing and aligning key data access protocols such as:

* Heliophysics API (HAPI)
* Virtual Solar Observatory (VSO)
* IVOA-based protocols (e.g. TAP, EPN-TAP)

The goal is to make Heliophysics data more accessible, interoperable, and scalable across missions, institutions, and tools.

## Scope

The working group focuses on data access interfaces, service patterns, client support, implementation guidance, and interoperability practices for heliophysics and adjacent domains. Current areas of interest include:

- Heliophysics API (HAPI)
- Virtual Solar Observatory (VSO)
- IVOA-based approaches, including TAP and EPN-TAP
- Related registry, metadata, and discovery mechanisms when they affect data access
- Emerging access patterns such as cloud-native data access, streaming, machine-readable API descriptions, and AI-assisted discovery, access and analysis

We provide a forum where data centers, missions, software projects, standards developers, and users can coordinate around practical access needs and interoperability gaps. We do not claim to own all Heliophysics data standards.

## Charter

Our working group charter defines scope, goals, and deliverables.

* [Read the Charter](Charter-(TBD))

* Jon V's [potential survey concept](Other-survey-DRAFT)

## Objectives

The overall aims of the working group are to:
* Promote interoperability across Heliophysics and adjacent domains
* Encourage collaboration between scientists, data providers, and engineers

To support these aims, activities of the working group will include:
* Survey and understand existing data access landscape
* Provide a forum for community members to exchange ideas on current capabilities and future directions
* Identify gaps in current data access capabilities
* Improve and evolve existing data access protocols (HAPI, TAP, VSO)
* Provide a web presence for projects to learn about the existing data access ecosystem:
  * list of and links to existing standards
  * place for projects to publish lessons learned and best practices for data access, distribution, etc
  * allow existing data centers and projects to publish their existing capabilities as well as data access needs and desirements; having these all in a public place emphasizes interoperability benefits (existing services, clients that they get for free)
* Support teams / projects / individuals seeking adoption of standardised APIs for their project / data centres; support options to consider:
  * existing projects with generic capability advertise existing office hours
  * organizing info and tutorial sessions at conferences
  * use GitHub or similar for managing async community questions
  * offer a centralized office hours
  * seminar series (fused with office hours?)
* Explore new data access protocols (e.g. streaming, cloud-native access) and keep members up to date on new developments

We are actively growing and seeking new members. Activities will be defined by the membership. Some options for future initiatives:
* could potentially offer a self-grading mechanism for projects to rate themselves (IVOA has a compliance assessment scale); this would require lots of work on a list of criteria (maintenance, documentation, open source, licensing, adherence to standards, multiple uses exist)
* could serve as a connection point to other data access groups in astronomy and Earth science
* could serve in an advisory capacity to IHDEA standards working group when additional access mechanisms apply to become an endorsed standard
* Identify ways that existing services can connect capabilities with AI-based techniques for access and analysis
  * one example: OpenAPI can allow automated tools to more easily use a service
  * Explore emerging standard aimed at making websites and services more compatible with LLMs and agents, enabling them to access data and interact with databases more easily. This is called the Model Context Protocol (MCP): https://modelcontextprotocol.io/docs/getting-started/intro


## Join the Working Group

We actively welcome participation from across the heliophysics community, including:

* Scientists
* Research Software Engineers
* Data providers
* Infrastructure specialists

How to join:
* 📧 Mailing list: (add Groups.io link here once created)
* 📝 Registration form: (add Google Form or similar)
* 💬 Or contact any of the WG leads directly

## Protocols Overview
This page provides an overview of key protocols used in the community.

* [Data Access Protocols Overview](Data-Access-Protocols-Overview)

## IHDEA Data Access Working Group Survey (Draft)

**Overview**

This survey aims to understand the current Heliophysics data access landscape, identify gaps, and guide future improvements in protocols and interoperability. It also seeks to understand current barriers to adopting internationally recognised Data Access Standards, and what the community needs to support broader adoption.

Your input will directly support the IHDEA Data Access Working Group objectives, including improving HAPI, TAP, VSO, exploring new approaches such as AI-assisted access and cloud-native data services, and promoting greater interoperability across the ecosystem.

Estimated time: 5–10 minutes

----
Proposal is to use a google forms survey like other working groups e.g
* https://docs.google.com/forms/d/e/1FAIpQLSdC_nqSR1bhxzCoUzU0AX7cGTbjvOzdoo2vyrGMGRMGHPUv2A/viewform

Proposed questions - WIP
Doubt: is it better to focus on people providing data services and then people consuming data services. Split the questions based on that?
JI: Data providers is one audience. By people consuming data services, do we want to reach the scientific community using services to get data, or people building applications on top of data APIs? Perhaps we can broaden "service providers" to mean anyone who provides a service either implementing a data protocol or building an application on top of data APIs.

**1. About the Respondent**

**My main interaction with data services is as a...**
- Scientist
- Data provider
- Engineer
- Other (please specify)

**Organisation / Project** (optional)
- Free text response

**Experience with heliophysics data services**
- Beginner
- Intermediate
- Advanced


**2. Current Usage**

**Which data access protocols do you currently use?** (select all that apply)
- HAPI
- TAP
- VSO
- Other (please specify)

**How frequently do you use these protocols?**
- Daily
- Weekly
- Occasionally
- Rarely

**What tools or clients do you use?**
- Free text response


**3. Current Difficulties**

**What are your biggest challenges with current data access approaches?**
- Free text response

**Rate the following (1 = poor, 5 = excellent):**
- Ease of use
- Documentation quality
- Performance
- Interoperability

**Where do things typically break or slow you down?**
- Free text response


**4. Standards Adoption & Barriers**

**How familiar are you with internationally recognised data access standards (e.g. HAPI, TAP, VSO)?**
- Very familiar
- Somewhat familiar
- Aware but not using
- Not familiar

**Does your project/service implement any standardised data access protocols?**
- Yes (fully)
- Partially
- No
- Not sure

**If not fully adopted, what are the main barriers?** (select all that apply)
- Lack of time/resources
- Complexity of implementation
- Lack of clear documentation
- Lack of perceived benefit
- Existing legacy systems
- Lack of community support
- Other (please specify)

**What would help you adopt existing standards?** (select all that apply)
- Better documentation
- Reference implementations
- Tooling / libraries
- Training or workshops
- Community support
- Clearer benefits / use cases
- Other (please specify)

**Additional comments on standards adoption**
- Free text response


**5. Gaps & Needs**

**What capabilities are currently missing in data access?**
- Free text response

**Which areas should be prioritised?** (select all that apply)
- Better APIs
- Streaming access
- Cloud-native access
- AI integration
- Interoperability improvements


**6. Future Direction**

**How interested are you in AI-assisted data access and analysis?**
- Very interested
- Somewhat interested
- Not interested

**Would machine-readable API descriptions (e.g. OpenAPI) improve usability?**
- Yes
- No
- Not sure

**Do you have ideas for new protocols or improvements?**
- Free text response


**7. Community & Collaboration**

**Would you participate in the following?**
- Office hours
- GitHub discussions
- Workshops / seminars

**How should the community share knowledge, best practices, and requirements?**
- Free text response


**8. Final Comments**

**Anything else you would like to add?**
- Free text response


**Notes for reviewers**
- Are any key topics missing?
- Are questions clear and unambiguous?
- Is the survey too long / too short?
- Will responses be actionable?

**Who to send survey to? (focus is data and tool providers, not necessarily scientists)**
 - DASH and IHDEA email list would cover many people; covers: VSO, HAPI, lots of tool providers
 - tools providers (PySPDEAS, SunPy, Autoplot, etc)
 - possible specifics: Madrigal, HamSCI
 - data centers: VSO, CDAWeb, DKIST, LASP LISIRD, NOAA NESDIS, NOAA SWPC
 - ESA contacts, CSA, JAXA, South Korean Space Agency, ISRA
 - recent NASA missions: PUNCH, HelioSWARM, IMAP (LASP), PSP (APL), SunCET, MUSE, CMEX, TRACERS, CINEMA, SELINE
 - ground based centers: Intermagnet, WDC, SuperMAG, SuperDARN
 - IVOA community
 - Helionauts


## Participants

Current list of participants 

* [Participants](Participants)

## Meetings
* Frequency: Monthly (TBC)
* Format: Remote
* Notes: (link to shared folder)

## Resources
* IHDEA: https://ihdea.net/
* Other IHDEA Working groups: https://ihdea.net/groups.html
* GitHub: https://github.com/ihde-alliance
* Wiki: https://github.com/IHDE-Alliance/data-access-working-group/wiki