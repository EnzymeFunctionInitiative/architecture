# IGB\-RSE ADR Lifecycle

Before reading this, see [How to use the IGB-RSE ADR Template](https://igb-rse.atlassian.net/wiki/spaces/Decisions/pages/1605655/How+to+use+the+IGB-RSE+ADR+Template)

This document specifies the process for getting an ADR ratified.

## Proposal

When a need for an ADR has been identified, it can be proposed to members of IGB-RSE in the #adr slack channel. Top level posts should resemble the [context](https://igb-rse.atlassian.net/wiki/spaces/Decisions/pages/1605655/How+to+use+the+IGB-RSE+ADR+Template#Context) section of the ADR document but should not include an ADR number. Discussions about the proposal should take place in a thread below the post. If there is significant interest in the proposal an investigator can be designated to formally define the problem and research options. Once an investigator has been picked, an ADR number can be assigned and a template created with the status set to “proposed”. **Only the Context, Decision Drivers, Options, Related ADRs, and References sections should be filled in during this phase**.

When the investigator finishes researching and documenting options, the status should be changed to “under review” and the ADR should be dispersed for review to the appropriate shareholders along with a timeframe for review. 

## Review

In the review phase, shareholders can make comments on the ADR proposal but should not edit the document directly. Once the review deadline has passed, a meeting should be scheduled to discuss the proposal. Comments should be addressed and participants should each express their views on the available options. New options may be suggested but need to be adequately researched to be included.

If there is agreement among the reviewers, the ADR can move to be ratified. If not, more research can be conducted by the investigator.

## Ratification

Ratification consists of filling out the Decision and Consequence sections of the ADR template. The content of these sections should reflect what was discussed in the meeting rather than any one person’s feelings about the matter. 

At this stage, the spelling, style, tone, language, and grammar of the ADR should be carefully reviewed to ensure it is error-free and unambiguous. Once it has been finalized, it should be sent to decision-makers for final approval. If there is consensus among decision-makers, the status may be changed to ratified. **Once a decision has been ratified, it cannot be changed except by deprecation or supersedence. **

Ratified documents should be socialized so that everyone affected by the decision is aware of it.

## Deprecation

At some point in the future it may be necessary to deprecate an ADR if the decision no longer addresses the problem it solved. If no replacement decision is needed, the ADR can be put up for deprecation. It should only be deprecated by those who ratified it; if those people are unavailable, the persons who work most closely with the domain of the ADR can deprecate it. A deprecated ADR should have its title updated to include “\[DEPRECATED\]” after the ADR number and before the ADR title.

## Superseding

An ADR can be superseded when the decision no longer addresses the problem it solved but a new approach does. To supersede an ADR, a new ADR that replaces it must first be proposed, reviewed and ratified. These related ADRs should reference each other in the “Related ADRs” sections of their documents. A superseded ADR should have its title updated to include “\[SUPERSEDED-###\]” after the ADR number and before the ADR title. The ### in the new tag is the number of the ADR that supersedes it.
