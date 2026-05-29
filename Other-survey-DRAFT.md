# IHDEA Data Access Working Group Community Survey

## Survey Introduction

**Help shape practical, interoperable heliophysics data access.**

The IHDEA Data Access Working Group is gathering input from the people who publish data, operate services, maintain APIs, build client libraries, and create scientific software that depends on heliophysics data access.

We want to understand what is working, what is hard, and what support would make standards-based data access more useful and easier to adopt. Your responses will help the working group prioritize documentation, tooling, tutorials, protocol improvements, and community support.

If these issues are of interest to you, please consider joining our mailing list or even joining the working group. We will have monthly meetings and are looking to sponsor occasional seminars and training events, depending on interests expressed in this survey.

Why join? If you have ever wondered why projects keep re-inventing the wheel, and then have wished for a better way, this working group will offer a way to join other seeking to reduce duplication and more importantly, improve Heliophysics science through better data access and standards.


**Audience:** data centers, mission data teams, service/API operators, research software engineers, tool developers, science platform teams, archive staff, and others who provide data or software services for the heliophysics community.

**Estimated time:** 8-10 minutes.

---

## Recommended Survey Structure

Use branching after Question 1 if the survey platform supports it. The same respondent may choose more than one role.

### 1. What do you provide or maintain?

Select all that apply.

- A national or public science data archive or data center
- A national or regional space weather center
- A mission (space- or ground-based), instrument, model, or project data service
- A web API, search service, or middleware layer
- A client library, analysis package, or command-line tool
- A visualization, browse, or data discovery application
- A science platform, workflow system, or notebook environment
- A metadata registry, catalog, or documentation system
- A standards specification, validator, or reference implementation
- I mainly use these services rather than provide them
- Other: ________

### 2. Which heliophysics data areas are most relevant to your work?

Select all that apply.

- In-situ time series measurements
- Solar images or image sequences
- Spectra or spectrograms
- Event lists or catalogs
- Quick-look (rapid-response, forecast) data products
- Ground-based observations
- Space weather operations products
- Model or simulation outputs
- Derived data products
- Metadata, registries, or discovery systems
- Cross-domain data involving planetary, astronomy, Earth science, or other communities
- Other: ________

### 3. Who are the main users of your service or software?

Select all that apply.

- Individual scientists downloading or analyzing data
- Scientific software packages or client libraries
- Other archives, data centers, or aggregators
- Mission or instrument teams
- Operational space weather users
- Education, outreach, or citizen-science users
- Internal users only
- Other: ________

### 4. How do users currently access your data or capabilities?

Select all that apply.

- Web interface
- Direct file download (such as stfp, http)
- Custom or project-specific API
- HAPI
- VSO
- TAP
- EPN-TAP
- SPASE registry or related metadata service
- Python client
- IDL, MATLAB, Java, JavaScript, Julia, or other language client
- Cloud object storage or cloud-native access pattern
- Bulk download or mirroring
- Not sure
- Other: ________

### 5. Which access methods are most important to your users today?

Choose up to five.

- Simple file download
- Time-range queries
- Parameter or variable selection
- Search by instrument, observatory, physical quantity, region, or event
- Programmatic API access
- Interactive browse and preview
- Access from Python or notebook environments
- Bulk access for large-scale analysis
- Cloud-adjacent or cloud-native access
- Streaming or near-real-time access
- Cross-archive or multi-instrument workflows
- Other: ________

### 6. Which standards or protocols does your team currently use?

Check all that apply.

- HAPI
- VSO
- TAP
- EPN-TAP
- SPASE registry or SPASE-related service
- DAS2
- CDAS web services
- Model Context Protocol (MCP) Server for AI-assisted access
- OpenAPI-described custom API
- Cloud-native access pattern
- Other relevant standard or protocol: ________


### 7. What are the biggest barriers to adopting standard data access interfaces?

Choose up to five.

- We do not know which standard best fits our data or users
- Implementation effort is too high for current staffing
- Existing services are stable, and change is risky
- Legacy systems or formats are difficult to map
- Documentation is incomplete, outdated, or hard to apply
- Examples do not match our use case
- Client-library support is insufficient
- Validation or testing tools are missing or hard to use
- Performance or scalability concerns
- Authentication, authorization, or restricted-access requirements
- Cloud or infrastructure constraints
- Unclear benefit to our users or sponsors
- Standards do not cover capabilities we need
- Other: ________


### 8. Over the next year, what changes do you expect for your service or software related to interoperability and standards-based data access?

Select all that apply.

- Our current service is stable, and we do not expect major access-interface changes.
- We are evaluating which standards or access mechanisms best fit our data and users.
- We plan to add one or more standard access mechanisms to an existing service.
- We plan to improve, expand, or better document an existing standards-based interface.
- We are building a new service and plan to incorporate established access standards from the start.
- We are building a new service but do not currently plan to use existing data access standards.
- We are migrating a legacy or custom service toward more standards-based access.
- We are deprecating, replacing, or consolidating older access mechanisms.
- We are not sure yet.
- Other: ________



### 9. Where do current standards work well for you?

Free text.

Prompt: Please share concrete examples, such as easier client support, better discovery, reduced custom code, improved cross-archive access, or easier integration with analysis tools.

### 10. Where do current standards fall short for your use cases?

Free text.

Prompt: Examples might include metadata expressiveness, query model, data volume, streaming, authentication, complex products, model outputs, image data, event-based search, or client/tool support.

### 11. What is one interoperability problem you wish the community would solve?

Free text.

Prompt: A good answer can be small and practical. For example: "make time-range access consistent across archives," "standardize how units are exposed," or "make it easier for Python tools to discover available parameters."

### 12. How valuable would the following working-group activities be to you?

Select all that apply.

- A plain-language guide to HAPI, VSO, TAP, EPN-TAP, and related access approaches
- Decision guidance: which standard fits which use case
- Reference implementations or starter templates
- Validators, test datasets, or compliance checks
- Office hours for implementers
- Tutorials or workshops at community meetings
- Short technical talks from teams describing implementation lessons learned
- A public list of heliophysics data services, supported protocols, and client tools
- A GitHub discussion space for questions, issues, and proposed improvements
- Guidance on AI-assisted data access, machine-readable service descriptions, and automated use of APIs
- Coordination with adjacent standards communities

### 13. Which formats for community support would you actually use?

Select all that apply.

- One-on-one or small-group office hours
- Public GitHub discussions or issue tracker
- Mailing list
- Slack, Matrix, Discord or similar chat
- Recorded tutorials
- Written implementation recipes
- Conference splinter sessions or workshops
- Short virtual seminars
- Code examples and executable notebooks
- I am unlikely to use community support resources
- Other: ________

### 14. What should the working group prioritize first?

Rank your top five.

- Clarify the landscape of existing data access standards
- Help providers choose appropriate standards
- Improve implementation documentation and examples
- Improve client libraries and tool integration
- Develop validators or compliance checks
- Identify gaps in current standards
- Support cloud-native or large-volume access patterns
- Support streaming or near-real-time access
- Improve cross-archive workflows
- Help providers prepare services for AI-assisted discovery, retrieval, and analysis
- Build a public catalog of services, APIs, clients, and adopters

### 15. How do you make your project descriptions machine-readable?

Choose one.

- We already publish OpenAPI, schema files, or similar machine-readable descriptions
- We plan to do this
- This would be useful, but we need guidance
- Maybe, but the benefit is unclear
- Not useful for our service
- Not applicable


### 16. What role do you expect AI-assisted tools to play in data access for your users?

Choose all that apply.

- Helping users discover relevant data products or services
- Translating science questions into data searches or API calls
- Generating code examples for retrieving and analyzing data
- Summarizing service documentation or metadata
- Connecting multiple archives or tools in a workflow
- Quality control, validation, or anomaly detection
- We are interested, but the practical use cases are unclear
- We are concerned about reliability, provenance, or reproducibility
- We do not expect AI-assisted tools to be relevant to our service
- Other: ________


### 17. Would you like to participate in the IHDEA Data Access Working Group?

Select all that apply.

- Yes, add me to the mailing list
- Yes, I may attend meetings occasionally
- Yes, I can present an implementation experience or use case
- Yes, I can help with documentation, examples, or tooling
- Yes, I can help review standards or requirements
- Maybe; send me more information
- Not at this time

### 18. Contact information

Optional.

- Name: ________
- Organization/project: ________
- Email: ________
- Country/region: ________
- May we follow up about your responses? Yes / No

### 19. Anything else the working group should know?

Free text.

Prompt: Share concerns, opportunities, use cases, lessons learned, or suggestions for making heliophysics data access more interoperable and easier to support.

---

## Optional Short Version

If the group wants a shorter survey for broad outreach, use only these questions:

1. What do you provide or maintain?
2. Which data/software areas are most relevant to your work?
3. How do users currently access your data or capabilities?
4. Which access methods are most important to your users today?
5. What would make your service or software more interoperable in the next year?
6. What are the biggest barriers to adopting or improving standard data access interfaces?
7. Which standards or protocols does your team currently implement, use, or evaluate?
8. What is one interoperability problem you wish the community would solve?
9. How valuable would the proposed working-group activities be to you?
10. What role do you expect AI-assisted tools to play in data access for your users?
11. Would you like to participate in the IHDEA Data Access Working Group?

---

## Suggested Outreach Language

Subject: Help shape practical heliophysics data access standards

The IHDEA Data Access Working Group is gathering input from data centers, mission teams, API operators, software developers, and science platform teams about the practical challenges of heliophysics data access.

We are especially interested in what would make standards such as HAPI, VSO, TAP, EPN-TAP, and related approaches easier to understand, implement, validate, and use from scientific software. We are also interested in how the community should prepare for AI-assisted approaches to data discovery, retrieval, and analysis.

The survey should take about 8-10 minutes. Your input will help prioritize documentation, tooling, office hours, tutorials, protocol improvements, and community coordination.

Survey link: [insert link]

We also welcome new participants in the working group, including people who can share implementation experience, use cases, requirements, or lessons learned.
