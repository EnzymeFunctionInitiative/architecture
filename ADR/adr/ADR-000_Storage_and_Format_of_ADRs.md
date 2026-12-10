# ADR\-000 [SUPERSEDED\-001] Storage and Format of ADRs

|  |  |
| --- | --- |
| Name | ADR-000 Storage and Format of ADRs |
| Status | Superseded |
| Date Proposed | 2024-2-29 |
| Date Ratified | 2024-03-29 |
| Confidence | 6 |
| Proposed by | Hunter DeMeyer |
| Decided by | Hunter DeMeyer, Joe Leigh, Nils Oberg |
| Reviewed by | Joe Leigh, Nils Oberg |

---

## Context

Documentation is essential to the longevity of software projects and software teams. It makes results reproducible, code reusable, and knowledge transferable. Beyond the level of individual projects, we need to have a record of larger organization-level decisions that guide the general practices we implement. Architectural decision records offer a standardized, descriptive way to propose, review, ratify, and deprecate our technical and organizational decisions. These decisions need to be able to be authored and accessed by technical and non-technical members of the team. 

## Decision Drivers

CNRG’s role is expanding to include Research Software Engineers. The eventual goal is to have a Research Software Engineering Group (RSEG) at the same organizational level as CNRG. To ensure that RSEG can provide consistent and high quality services to faculty at IGB, it is necessary to capture the decisions made by the group so that they may be referenced, understood, and upheld. RSEG’s ADR implementation may be studied by CNRG for adoption but CNRG's exclusive needs should exert minimal influence on RSEG's decisions.

## Options

|  | **Name** | **Advantages** | **Disadvantages** |
| --- | --- | --- | --- |
| 1 | Using Github to host ADRs | - Fits into canonical developer workflows - Issue tracking could be used for proposal | - ADRs will not change after ratification, version control becomes superfluous - Requiring git interactions could bar non-technical stakeholders from contributing |
| 2 | Use Box to host ADRs | - Box is already used for administrative documents in CNRG - No additional account needed outside of NetID - Easy to share documents with people outside CNRG | - Box might not be supported by the university forever - Hard to collaborate on documents - Does not render markdown as HTML |
| 3 | Use LaTeX to write ADRs | - Supports complex typographical features, produces portable documents - Rendered documents would look familiar to academics | - No good way to render multi-line code segments - LaTeX has a learning curve - Would need to maintain LaTeX source and rendered PDFs and a toolchain to do the conversion |
| 4 | Use Word to write ADRs | - Universal familiarity - Typesetting is easy | - Word documents are a proprietary format - Would need to maintain Word document source and potentially PDF version - Not well supported on linux |
| 5 | Use Markdown to write ADRs | - Easy access to typographical features that are most-used by technical documents - Easy to learn - Non-proprietary format | - Need to render markdown to HTML - There are several flavors of markdown |
| 6 | Use Confluence to host ADRs | - Polished knowledge base service familiar to developers - easy to grant access to new people - Supports markdown but also has WYSIWYG editor for less-technical contributors - Supports document templates | - Users need an account on the confluence site - Will cost money if free storage amount or user allocation is exceeded - Documents are not easy to extract if we migrate away |
| 7 | Use BookStack to host ADRs | - pages are stored in plain markdown files - free and open source - supports document templates | - would have to self host - unlikely to be widely know by developers |

## Decision

#### Chosen Option: #6: Use Confluence to Host ADRs

Accessibility and familiarity are key factors in this decision. Confluence offers technical users the ability to write in markdown while maintaining a WYSIWYG interface for nontechnical stakeholders. Pages can be easily created, cloned from templates, published, commented on, revised, linked, organized, and shared (via public-access link or PDF export). Users can be tagged on documents or in comments. The service offers free access for \<2GB of data (which is a lot of text) and \<10 users, meaning there was zero buy in from CNRG in terms of funding or technical provisions to start using it.

Newly hired but experienced developers will immediately be familiar with Confluence. Its use will lend a degree of legitimacy to the group as one that is focused on software engineering. Additionally, it is a flexible platform that can host documentation of many forms besides ADRs and will offer a centralized place to which we can direct new hires and curious collaborators.

### Assumptions

When needed, indefinite funding will be available to support Confluence.

## Consequences

Confluence will be a permanent budget item and we will be subjected to price increases. Our data would be difficult to extract from confluence.

### Risks

ADRs would need to be migrated if funding for Confluence goes away. This would likely involve manually copying to the new solution.

## Related ADRs

| **ADR** | **Relationship** |
| --- | --- |
| ADR\-001 Storage and Format of ADRs | This ADR is superseded by ADR\-001 |

## References

|  |  |
| --- | --- |
| [ADR GitHub Organization](https://adr.github.io/) | Seems to be the definitive source for ADRs. Offers lots of links to implementation guides and the theory of decision records without being opinionated. |
| [Sustainable Architecture Design Decisions](https://www.infoq.com/articles/sustainable-architectural-design-decisions/) | Advocates for using the term “decisions” because “architecture” seems to confuse developers. Truthfully, these documents capture all sorts of decisions about software projects so we should probably just call them “decision records”.  Or each document is “A Decision Record”. |
| [joelparkerhenderson ADR example](https://github.com/joelparkerhenderson/architecture-decision-record?tab=readme-ov-file#how-to-start-using-adrs-with-tools) | The example I (Hunter) like best. |
| [MADR](https://adr.github.io/madr/) | Another template for ADRs |
| [How to create Architectural Decision Records (ADRs) — and how not to](https://www.ozimmer.ch/practices/2023/04/03/ADRCreation.html) | Archive of Design Rationale as an alternative to Architecture Decision Record. I don’t think its much of an improvement. The ADR GitHub Organization suggested “Any Decision Record”. Whatever it breaks down to, “decision record” and “ADR” should be interpreted as the same. |
