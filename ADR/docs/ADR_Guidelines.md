# ADR Guidelines

This document summarizes [ADR Resources](https://igb-rse.atlassian.net/wiki/spaces/Decisions/pages/720904/ADR+Resources) and serves as a usage guide for the ADR template.


## Design of IGB-RSE ADRs

An ADR can take on many forms, but relies upon four main sections.

1. The *context* is the situation from which the need for a decision arises. It should include background information on why a decision must be made, as prescriptive text or an illustrative story (similar to a user-story in agile). The context can include questions, but should conclude with a concise, thetical, assertive problem statement. 
2. The *options *section enumerates the potential solutions considered in the decision process. It objectively records the discussed merits and faults of each approach. Efforts should be made to minimize biases. The goal of this section is to demonstrate due diligence and to dispel posterior arguments about options that were not chosen or seen as not considered.
3. The *decision *section denotes which of the above enumerated options was ultimately chosen. It should include thorough justification of the choice, and might concede some limitations imposed by it. 
4. The *consequences *section further justifies the decision by acknowledging the drawbacks it brings. It should specify why, in light of each disadvantage, the decision still adequately solves the problem.

Looking through [joelparkhenderson's collection of ADR templates](https://github.com/joelparkerhenderson/architecture-decision-record?tab=readme-ov-file), there are a few additional sections that more acutely address the three main themes. 

From the MADR template, I like the “Decision Drivers” section as a place to include business or social influences on the decision making process. I also like the metadata table at the top of the document which details the timeline, status, and persons involved with the ADR. We need this because confluence does not clearly track this information as git would.

I borrowed the “Related ADRs” and “References” sections from the EdgeX template. When our ADL is large, the former section should be helpful for those who do not yet have a deep knowledge of our decisions. The latter helps demonstrate due diligence and objectivity, and aligns with the standard practices of the academics with whom we work.

The Planguage template caused the inclusion of the “Assumptions” subsection underneath the Decision, and the “Risks” subsection under the Consequences. These may have been included in their respective supersections anyway, but considering their importance and inclination to be stated implicitly it is good to include a designated space for them.

## Writing ADRs

An ADR document should always reflect a past conversation or meeting. ADRs should only be proposed when a consensual need has been identified for one. The recording of a decision is not the same as making the decision; decisions should be made in meetings and recorded in ADRs. They are more akin to legal precedent than legislation.

The tone of an ADR should be factual and unbiased. Sarcasm, vitriolic vendor descriptions, marketing language, and allusions to popular opinions are not appropriate. Every effort should be made to ensure that the final ADR meets a high editorial standard. Grammar should be carefully reviewed so that decisions are unambiguous. 

There is no length requirement or limit for an ADR but they should be scoped such that they address one specific issue. Amalgamating several issues, even on the temporal axis, should be avoided. This might mean proposing ADRs that address the same  problem in the short- and long-term.

See also [How to use the IGB-RSE ADR Template](https://igb-rse.atlassian.net/wiki/spaces/Decisions/pages/1605655/How+to+use+the+IGB-RSE+ADR+Template)
