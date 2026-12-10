# ADR\-001 Storage and Format of ADRs

|  |  |
| --- | --- |
| Name | ADR-001 Storage and Format of ADRs |
| Status | Proposed |
| Date Proposed | 2026-12-09 |
| Date Ratified | YYYY-MM-DD |
| Confidence | 8 |
| Proposed by | Nils Oberg |
| Decided by | |
| Reviewed by | |

---

## Context

Documentation is essential to the longevity of software projects and software teams. It makes results reproducible, code reusable, and knowledge transferable. Beyond the level of individual projects, we need to have a record of larger organization-level decisions that guide the general practices we implement. Architectural decision records offer a standardized, descriptive way to propose, review, ratify, and deprecate our technical and organizational decisions. These decisions need to be able to be authored and accessed by technical and non-technical members of the team.

Software development has begun to include AI-based agents, and external collaboration has become an important part of our research.

## Decision Drivers

ADR-000 specified the storage of ADRs inside of the proprietary Confluence system, and this is no longer a viable solution. AI-based agents and external collaborators need to view decision records in order to effectively contribute to IGB-RSE.

CNRG’s role is expanding to include Research Software Engineers. The eventual goal is to have a Research Software Engineering Group (RSEG) at the same organizational level as CNRG. To ensure that RSEG can provide consistent and high quality services to faculty at IGB, it is necessary to capture the decisions made by the group so that they may be referenced, understood, and upheld. RSEG’s ADR implementation may be studied by CNRG for adoption but CNRG's exclusive needs should exert minimal influence on RSEG's decisions.

## Options

|  | **Name** | **Advantages** | **Disadvantages** |
| --- | --- | --- | --- |
| 1 | Using GitHub to host ADRs | <ul><li>Fits into canonical developer workflows</li><li>Issue tracking could be used for proposal</li><li>Common platform for external researchers to collaborate on software development</li><li>AI-based agents are adept at reading GitHub repositories</li></ul> | <ul><li>ADRs will not change after ratification, version control becomes superfluous</li><li>Requiring git interactions could bar non-technical stakeholders from contributing</li></ul> |
| 2 | Use Box to host ADRs | <ul><li>Box is already used for administrative documents in CNRG</li><li>No additional account needed outside of NetID</li><li>Easy to share documents with people outside CNRG</li></ul> | <ul><li>Box might not be supported by the university forever</li><li>Hard to collaborate on documents</li><li>Does not render markdown as HTML</li><li>Not practical for coding agents to read</li></ul> |
| 3 | Use LaTeX to write ADRs | <ul><li>Supports complex typographical features, produces portable documents</li><li>Rendered documents would look familiar to academics</li></ul> | <ul><li>No good way to render multi-line code segments</li><li>LaTeX has a learning curve</li><li>Would need to maintain LaTeX source and rendered PDFs and a toolchain to do the conversion</li></ul> |
| 4 | Use Word to write ADRs | <ul><li>Universal familiarity</li><li>Typesetting is easy</li></ul> | <ul><li>Word documents are a proprietary format</li><li>Would need to maintain Word document source and potentially PDF version</li><li>Not well supported on Linux</li><li>Not practical for coding agents to read</li></ul> |
| 5 | Use Markdown to write ADRs | <ul><li>Easy access to typographical features that are most-used by technical documents</li><li>Easy to learn</li><li>Non-proprietary format</li><li>Trivial for coding agents to read</li></ul> | <ul><li>Need to render markdown to HTML</li><li>There are several flavors of markdown</li></ul> |
| 6 | Use Confluence to host ADRs | <ul><li>Polished knowledge base service familiar to developers</li><li>easy to grant access to new people</li><li>Supports markdown but also has WYSIWYG editor for less-technical contributors</li><li>Supports document templates</li></ul> | <ul><li>Users need an account on the confluence site</li><li>Will cost money if free storage amount or user allocation is exceeded</li><li>Documents are not easy to extract if we migrate away</li><li>Not practical for coding agents to read</li></ul> |
| 7 | Use BookStack to host ADRs | <ul><li>Pages are stored in plain markdown files</li><li>Free and open source</li><li>Supports document templates</li></ul> | <ul><li>Would have to self host</li><li>Unlikely to be widely know by developers</li><li>Not practical for coding agents to read</li></ul> |

## Decision

Supersedes ADR-000.

### Chosen Option: #1: Use GitHub to host ADRs

Accessibility for external collaborators and AI agents are key factors in this decision. While Confluence offers significant value (markdown, WYSIWYG interface for nontechnical stakeholders), requiring users to have a Confluence account is not practical and the free version of Confluence doesn't allow public pages. ADRs are written in Markdown on GitHub and the process of creating an ADR is idiomatic to software engineers and AI agents. The same process used for development (GitHub issue -> commits -> PR -> review -> merge) lends itself well to ADR proposal and ratification. The service is free, and allows IGB-RSE to contribute to the field of software development in academia by providing resources that other organizations can replicate.

Newly hired but experienced developers will immediately be familiar with GitHub. Its use will lend a degree of legitimacy to the group as one that is focused on software engineering.

### Assumptions

This requires a public repository for optimal use.

## Consequences


### Risks


## Related ADRs

| **ADR** | **Relationship** |
| --- | --- |
| ADR\-000 Storage and Format of ADRs | This proposed ADR supersedes ADR\-000 |

## References

|  |  |
| --- | --- |
| [ADR GitHub Organization](https://adr.github.io/) | Seems to be the definitive source for ADRs. Offers lots of links to implementation guides and the theory of decision records without being opinionated. |
| [Sustainable Architecture Design Decisions](https://www.infoq.com/articles/sustainable-architectural-design-decisions/) | Advocates for using the term “decisions” because “architecture” seems to confuse developers. Truthfully, these documents capture all sorts of decisions about software projects so we should probably just call them “decision records”.  Or each document is “A Decision Record”. |
| [joelparkerhenderson ADR example](https://github.com/joelparkerhenderson/architecture-decision-record?tab=readme-ov-file#how-to-start-using-adrs-with-tools) | The example I (Hunter) like best. |
| [MADR](https://adr.github.io/madr/) | Another template for ADRs |
| [How to create Architectural Decision Records (ADRs) — and how not to](https://www.ozimmer.ch/practices/2023/04/03/ADRCreation.html) | Archive of Design Rationale as an alternative to Architecture Decision Record. I don’t think its much of an improvement. The ADR GitHub Organization suggested “Any Decision Record”. Whatever it breaks down to, “decision record” and “ADR” should be interpreted as the same. |
