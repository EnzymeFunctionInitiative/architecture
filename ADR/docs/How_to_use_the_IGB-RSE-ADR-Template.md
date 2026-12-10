# How to use the IGB\-RSE ADR Template

Be sure to read [ADR Guidelines](https://igb-rse.atlassian.net/wiki/spaces/Decisions/pages/1540110/ADR+Guidelines) before reading this page

### Metadata Table

The metadata table should be kept up to date at all times. The number of the ADR should always be incremented by one from the most recently proposed ADR, but because of deprecation, not all ADR numbers should be seen as permanently valid. ADR numbers may not be reused. ADR numbers should always be formatted with leading zeros such that they include three digits.

If an ADR’s status is deprecated, a short justification should be given in the table. Suppose we had previously ratified an ADR that chose a programming language, then subsequently ratified an ADR to specify which library should be used for certain purposes. If we later stop using the language, we can deprecate the library-choice ADR with the following statement

> Deprecated - source language is no longer used

This could also reference other ADRs that deprecate or supersede the language choice ADR.

The confidence field of the metadata table is meant to indicate how sure the deciders are at the time of ratification. It reflects the fact that those that ratify the ADR have no divine prescience and that some decisions are difficult to make authoritatively.

Changes to the metadata table should be minimal; after ratification, only the status and confidence level may change. The confidence level may only increase; if a decrease is desired, deprecation should be discussed.

### Context

The context section should describe the situation from which the need for a decision arises. It should include background information on why a decision must be made, as prescriptive text or an illustrative story (similar to a user-story in agile). The context can include questions, but should conclude with a concise, thetical, assertive problem statement.

### Decision Drivers

This section is optional and can be removed completely if not used. It is meant to provide a space that captures non-technical or non-functional influences on the decision, such as talent availability, funding, interoperability considerations, or technical competency of the end user. It might be considered a distillation of some of the information in the Context section. Items may also correspond to ASRs. Lists and paragraphs are both acceptable formats for this section.

### Options

This section enumerates the potential solutions considered in the decision process. It objectively records the discussed merits and faults of each approach. Efforts should be made to minimize biases. The goal of this section is to demonstrate due diligence and to dispel posterior arguments about options that were not chosen or seen as not considered.

### Decision

This section denotes which of the above enumerated options was ultimately chosen. After clearly stating the selected choice by number and name, it should include thorough justification of the choice, and might concede some limitations imposed by it. It should still be unbiased, but can express confidence in the decision

#### Assumptions

This subsection collects the underlying assumptions on which the decision was based, if there were any. It might be thought of as a contingency or a set of criteria for later deprecation. If no assumptions were made, the section should say “None.”

### Consequences

This section further justifies the decision by acknowledging the drawbacks it brings. It should specify why, in light of each disadvantage, the decision still adequately solves the problem. The emphasis should be on negative consequences; positive consequences can be incorporated into the Decision section.

#### Risks

This subsection should define the risks incurred by the decision. This serves to demonstrate that the decision was thoroughly evaluated.

### Related ADRs

This is simply a list of ADRs that address similar or related topics. Each item should be the full number and name of the ADR and should link to the respective ADR document.

### References

This section records the sources from which the options were collected, or on which the decision was based. To aid those reading the document in the future, each source should be accompanied by a short description of what it offers or what was used from it.

Next, have a look at [IGB-RSE ADR Lifecycle](https://igb-rse.atlassian.net/wiki/spaces/Decisions/pages/2031641/IGB-RSE+ADR+Lifecycle) to learn how to propose an ADR
