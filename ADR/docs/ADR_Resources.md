# ADR Resources

This is a curated selection of readings and resources for ADR implementation. These items will inform ADR-000 Structure of Decision Records

|  |  |
| --- | --- |
| [ADR GitHub Organization](https://adr.github.io/) | Seems to be the definitive source for ADRs. Offers lots of links to implementation guides and the theory of decision records without being opinionated. |
| [Sustainable Architecture Design Decisions](https://www.infoq.com/articles/sustainable-architectural-design-decisions/) | Advocates for using the term “decisions” because “architecture” seems to confuse developers. Truthfully, these documents capture all sorts of decisions about software projects so we should probably just call them “decision records”.  Or each document is “A Decision Record”. |
| [joelparkerhenderson ADR example](https://github.com/joelparkerhenderson/architecture-decision-record?tab=readme-ov-file#how-to-start-using-adrs-with-tools) | The example I like best so far. |
| [MADR](https://adr.github.io/madr/) | Another template for ADRs |
| [How to create Architectural Decision Records (ADRs) — and how not to](https://www.ozimmer.ch/practices/2023/04/03/ADRCreation.html) | Archive of Design Rationale as an alternative to Architecture Decision Record. I don’t think its much of an improvement. The ADR GitHub Organization suggested “Any Decision Record”. Whatever it breaks down to, “decision record” and “ADR” should be interpreted as the same. |

# Terminology

| **Term** | **Definition** |
| --- | --- |
| ADR | A\* decision record. A single document that describes a decision. It contextualizes the problem, outlines solutions considered, and justifies the one chosen |
| ADL | A\* decision log. A collection (list) of ADRs. The Decisions space on confluence will have one or more ADLs. |
| ASR | A\* significant requirement. These can be thought of like user stories in agile. They guide the decision and possibly define the need for it. |

# Remaining Questions

With the above information in mind, I want to think through a few items before we start writing ADRs.

- How should ADRs and ADLs be organized? Some ADRs will apply to all code we write, but some projects may grow large enough or complex enough to require their own ADRs. How can we minimize duplicated effort while ensuring that ADRs are still FAIR?
- What should the standard process be for ADR authoring, and where should progress be tracked? Should all ADRs be based in ASRs or can we use developer biases? How long should we spend considering alternative solutions? How much input should we seek? How do we resolve conflicting opinions on the best decision? Are decision records mutable? Are decisions mutable/overwritable and if so how do we deprecate old ADRs?
- How do we enforce ADRs, especially in codebases we did not start?
- What differentiates ADRs from coding standards? Do we enact coding standards with ADRs?
