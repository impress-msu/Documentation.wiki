**_TODO: Create requirements template that also explains how to use the template_**
<!-- # Template and Explanation of Requirements Specifications  -->

- [Purpose](#purpose)
- [Glossary](#glossary)
- [Template](#template)
  - [[\<Related Epic*>] \<Name> (\<Related Issue>\<:x: or :heavy_check_mark:>)](#related-epic-name-related-issuex-or-heavy_check_mark)
- [Examples](#examples)
  - [[Tests] PLC Server Mock (NestServer#6 :x:)](#tests-plc-server-mock-nestserver6-x)
  - [Thin Android client (NestApp#11 :heavy_check_mark:)](#thin-android-client-nestapp11-heavy_check_mark)
  - [System Status 'In Transition' and 'Disabled' states (NestServer#24 :x:)](#system-status-in-transition-and-disabled-states-nestserver24-x)
  - [Matching behavioral processes to implementation diagrams (Documentation#5 :x:)](#matching-behavioral-processes-to-implementation-diagrams-documentation5-x)

## Purpose
The purpose of this template is to promote consistent and well documented project requirements. Project requirements should provide value, be implementation independent _(mostly)_, and have defined completion criteria. These project requirements also have their own internal requirements indicating hwo they should be carried out and when they are considered complete.  

## Glossary
| Term | Defintion |
| :-: | --- |
| Name | Short descriptive name, should match related issue. |
| Priority | Scale 0 - 4. `0:Break-in or critical`, `2:Implement when ready`, `4:Wish list`
| Epic | Large goals with multiple sub-issues.<br/> _Ex. Nest Wiki, Web Port, Power System API_ |
| Issue | Filed issue on a GitHub repo visible on project board. Formatted as `<Repo>#<Number>`. An open issue (:x:) is incomplete, while a closed issue (:heavy_check_mark:) is completed. <br/>  _Ex. NestDebugServer#2, Documentation#6_
| Client | The entity requesting the requirement or benefiting the most. |
| Desire | The behavior or functionality to be implemented |
| Value | The reason and benefits of adding the desire |
| Implementation requirement | A requirement that impacts how or when this feature should be implemented. |
| Non-functional requirement | A requirement that cannot be captured by an automated test or short code scan.<br/> _Ex: timing, compatibility, maintainability, concurrency integrity_ |
| Acceptance criteria | List of goals that can be checked either by running the behavior or by reading the code. Used to define a requirement as finished and are written in past-tense; passing and failing use-cases are a subset of these criteria.<br/> _Ex: returned values, UI test, documentation_ |
| Passing use-case | Expected set of inputs that trigger the functionality properly, and the expected output. |
| Failing use-case | Expected set of inputs that break the functionality or are rejected, and how the error should be handled. |
<br/>

## Template
Replace all instances of `<Property>` items with their actual content.\
\* Please note the `<Related Epic>` property is omitted if it is not part of an epic.

---
### [\<Related Epic*>] \<Name> (\<Related Issue>\<:x: or :heavy_check_mark:>)
 - **Priority:** \<Priority :zero:-:four:>
 - **As a** \<Client>,<br/> **I want** \<Desire>,<br/> **so I can** \<Value>.
 - **It must:**
   * [ ] \<Implementation requirements>
   * [ ] \<Non-functional requirements>
 - **Acceptance criteria:**
   * [ ] \<Passing use-cases>
   * [ ] \<Failing use-cases>
   * [ ] \<Other acceptance criteria>

---

<!-- Unused templates below

| (Optional)[\<Related Epic>] \<Name> (\<Related Issue>\<:x: or :heavy_check_mark:>)
| ---
| **Priority:** \<Priority :zero:-:four:>
| **As a** \<Client>,<br/> **I want** \<Desire>,<br/> **so I can** \<Value>.
| **It must** \<Non-functional requirements>.
| **It is finished when** \<Acceptance criteria>.

or

| (Optional)[\<Related Epic>] \<Name> (\<Related Issue>\<:x: or :heavy_check_mark:>)
| ---
| **Priority:** \<Priority :zero:-:four:>
| **As a** \<Client>,<br/> **I want** \<Desire>,<br/> **so I can** \<Value>.
| |
| **Non-functional requirements:**
| \<Non-functional requirements>
| |
| **Acceptance criteria:**
| \<Acceptance criteria>
-->

<br/>

## Examples

---
### [Tests] PLC Server Mock (NestServer#6 :x:)
 - **Priority:** :one:
 - **As a** project maintainer,<br/> **I want** a software stand-in for the PLC hardware,<br/> **so I can** verify the project's operations safely without risk of physical damage or harm.
 - **It must:**
   * [ ] Handle future expansions
   * [x] Handle calls in under 100ms
 - **Acceptance criteria:**
   * [x] Server trigged each input on the mock
   * [ ] Mock replicated every PLC configuration
   * [ ] Server recognized changes in each mock output

---

### Thin Android client (NestApp#11 :heavy_check_mark:)
 - **Priority:** :two:
 - **As a** NEST user,<br/> **I want** an Andorid app that takes me to the NEST UI controls,<br/> **so I can** use an Android tablet to control the trailer.
 - **It must:**
   * [x] Be compatible with 95%+ of anroid devices
   * [x] Operate on a network without internet access
   * [x] Be installable as an app and not a web page
 - **Acceptance criteria:**
   * [x] With a correct IP input, app connected and displayed UI
   * [x] With a denied IP input, app displayed an error and reprompted the user
   * [x] With a timedout IP input, app displayed an error and reprompted the user
   * [x] App remembered the most recent input between session
   * [x] User interacted with displayed UI via app equally as well as via browser

---

### System Status 'In Transition' and 'Disabled' states (NestServer#24 :x:)
 - **Priority:** :two:
 - **As a** NEST user,<br/> **I want** the UI to know if a hardware system is moving or disabled,<br/> **so I can** better understand the current configuration of the trailer.
 - **It must:**
   * [ ] Disabled state is dependent on **Feature gating on checks and endpoints (NestServer#28 :x:)**
 - **Acceptance criteria:**
   * [ ] Each system returned disabled when they were gated
   * [ ] Moving systems returned an in transition state
   * [ ] Systems returned their open or closed position when they were enabled and stopped moving 

---

### Matching behavioral processes to implementation diagrams (Documentation#5 :x:)
 - **Priority:** :three:
 - **As a** project manager,<br/> **I want** the process boxes in the behavioral diagrams to have matching implementation diagrams,<br/> **so I can** understand how the project handles each of its flows.
 - **It must:**
 - **Acceptance criteria:**
   * [ ] Each purple process box had an associated implementation diagram explaining it
   * [ ] Process boxes and implementation diagrams shared the same names 

---
