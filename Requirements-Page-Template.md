**_TODO: Create requirements template that also explains how to use the template_**
<!-- # Template and Explanation of Requirements Specifications  -->

- [Purpose](#purpose)
- [Glossary](#glossary)
- [Template](#template)
- [Examples](#examples)

## Purpose
The purpose of this template is to promote consistent and well documented requirements. Requirements should provide value, be implementation independent _(mostly)_, and have defined completion criteria.\

## Glossary
| Term | Defintion |
| :-: | --- |
| Name | Short descriptive name, should match related issue. |
| Priority | Scale 0 - 4. `0:Break-in or critical`, `2:Implement when ready`, `4:Wish list`
| Epic | Large goals with multiple sub-issues.<br/> _Ex. Nest Wiki, Web Port, Power System API_ |
| Issue | Filed issue on a GitHub repo visible on project board. Formatted as `<Repo>#<Number>`.<br/>  _Ex. NestDebugServer#2, Documentation#6_
| Client | The entity requesting the requirement or benefiting the most. |
| Desire | The behavior or functionality to be implemented |
| Value | The reason and benefits of adding the desire |
| Non-functional requirement | A requirement that cannot be captured by an automated test.<br/> _Ex: timing, compatibility, maintainability, concurrency integrity_ |
| Acceptance criteria | List of goals that can be checked either by running the behavior or by reading the code. Used to define a requirement as finished; passing and failing use-cases are a subset of these criteria.<br/> _Ex: returned values, UI test, documentation_ |
| Passing use-case | Expected set of inputs that trigger the functionality properly, and the expected output. |
| Failing use-case | Expected set of inputs that break the functionality or are rejected, and how the error should be handled. |
<br/>

## Template

---
### (Optional)[\<Related Epic>] \<Name> (\<Related Issue>\<:x: or :heavy_check_mark:>) <!-- omit in toc -->
 - **Priority:** \<Priority :zero:-:four:>
 - **As a** \<Client>,<br/> **I want** \<Desire>,<br/> **so I can** \<Value>.
 - **It must:**
   + [ ] \<Non-functional requirements>
 - **Acceptance criteria:**
   * [ ] \<Passing use-cases>
   * [ ] \<Failing use-cases>
   * [ ] \<Other acceptance criteria> <!-- omit in toc -->
---

or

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
<br/>

## Examples

---
### [Tests] PLC Server Mock (NestServer#6 :x:) <!-- omit in toc -->
 - **Priority:** :one:
 - **As a** project maintainer,<br/> **I want** a stand-in for for the PLC,<br/> **so I can** verify the project's operations safely.
 - **It must:**
   + [ ] Handle future expansions
   + [ ] Handle calls in under 100ms
 - **Acceptance criteria:**
   * [ ] Server can trigger each input
   * [ ] Mock can replicate every PLC configuration
   * [ ] Server can recognize changes in each mock output <!-- omit in toc -->
---

or

| [Tests] PLC server Mock (NestServer#6 :x:)
| ---
| **Priority:** :one:
| **As a** project maintainer,<br/> **I want** a stand-in for for the PLC,<br/> **so I can** verify the project's operations safely.
| **It must** be capable of future expansions and handle PLC calls in under 100ms.
| **It is finished when** the server can trigger each input, the mock can replicate every PLC configuration, and the server can recognize changes in each mock output.

or

| [Tests] PLC server Mock (NestServer#6 :x:)
| ---
| **Priority:** :one:
| **As a** project maintainer,<br/> **I want** a stand-in for for the PLC,<br/> **so I can** verify the project's operations safely.
| |
| **Non-functional requirements:**
| - Handle future expansions
| - Handle calls in under 100ms
| |
| **Acceptance criteria:**
| - The server can trigger each input
| - The mock can replicate every PLC configuration
| - The server can recognize changes in each mock output