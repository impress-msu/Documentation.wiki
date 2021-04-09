
- [Purpose](#purpose)
- [Glossary](#glossary)
- [Template](#template)
  - [[\<Area of work>] \<Name>](#area-of-work-name)
- [Examples](#examples)
  - [[Tests] PLC Server Mock](#tests-plc-server-mock)
  - [[App] Thin Android client](#app-thin-android-client)
  - [[Trailer controller] System Status 'In Transition' and 'Disabled' states](#trailer-controller-system-status-in-transition-and-disabled-states)
  - [[Documentation] Matching behavioral processes to implementation diagrams](#documentation-matching-behavioral-processes-to-implementation-diagrams)

## Purpose
This template is to be used when creating software tasks and GitHub issues. These tasks and issues will behave much like project requirements. The purpose is to promote consistent and well documented project requirements. These are the smallest units of work, and they should relate one-to-one with GitHub's issues, with feature branches, and with pull requests. It is expected that there will be many requirements/tasks, so management of these will be left to the [Project Board](https://github.com/orgs/impress-msu/projects) rather than this wiki.

Project requirements/tasks should provide value, be implementation independent _(mostly)_, and have defined completion criteria. These project tasks also have their own internal requirements indicating how they should be carried out and when they are considered complete.  

## Glossary
| Term | Definition |
| :-: | --- |
| Name | Short descriptive name, should match related issue. |
| Priority | Scale 0 - 4. `0:Break-in or critical`, `2:Implement when ready`, `4:Wish list`
| Area of work | The general area of change or purpose.<br/> _Ex. Nest Wiki, Web Port, Power System API_ |
| Client | The entity requesting the requirement/task or benefiting the most. |
| Desire | The behavior or functionality to be implemented |
| Value | The reason and benefits of adding the desire |
| Implementation requirement | A requirement that impacts how or when this feature should be implemented. |
| Non-functional requirement | A requirement that cannot be captured by an automated test or short code scan.<br/> _Ex: timing, compatibility, maintainability, concurrency handling, data integrity_ |
| Acceptance criteria | List of goals that can be checked either by running the behavior or by reading the code. Used to define a task as finished and are written in past-tense; passing and failing use-cases are a subset of these criteria.<br/> _Ex: returned values, UI test, documentation_ |
| Passing use-case | Expected set of inputs that trigger the functionality properly, and the expected output. |
| Failing use-case | A set of inputs known to break the functionality or be rejected, and how the error should be handled. |

<br/>

## Template
Replace all instances of `<Property>` items with their actual content.\

---
### [\<Area of work>] \<Name>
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

<br/>

## Examples

---
### [Tests] PLC Server Mock
 - **Priority:** :one:
 - **As a** project maintainer,<br/> **I want** a software stand-in for the PLC hardware,<br/> **so I can** verify the project's operations safely without risk of physical damage or harm.
 - **It must:**
   * [ ] Handle future expansions
   * [x] Handle calls in under 100ms
 - **Acceptance criteria:**
   * [x] Server triggered each input on the mock
   * [ ] Mock replicated every PLC configuration
   * [ ] Server recognized changes in each mock output

---

### [App] Thin Android client
 - **Priority:** :two:
 - **As a** NEST user,<br/> **I want** an Android app that takes me to the NEST UI controls,<br/> **so I can** use an Android tablet to control the trailer.
 - **It must:**
   * [x] Be compatible with 95%+ of android devices
   * [x] Operate on a network without internet access
   * [x] Be installable as an app and not a web page
 - **Acceptance criteria:**
   * [x] With a correct IP input, app connected and displayed UI
   * [x] With a denied IP input, app displayed an error and reprompted the user
   * [x] With a timed out IP input, app displayed an error and reprompted the user
   * [x] App remembered the most recent input between session
   * [x] User interacted with displayed UI via app equally as well as via browser

---

### [Trailer controller] System Status 'In Transition' and 'Disabled' states
 - **Priority:** :two:
 - **As a** NEST user,<br/> **I want** the UI to know if a hardware system is moving or disabled,<br/> **so I can** better understand the current configuration of the trailer.
 - **It must:**
   * [ ] Disabled state is dependent on **Feature gating on checks and endpoints
 - **Acceptance criteria:**
   * [ ] Each system returned disabled when they were gated
   * [ ] Moving systems returned an in transition state
   * [ ] Systems returned their open or closed position when they were enabled and stopped moving 

---

### [Documentation] Matching behavioral processes to implementation diagrams
 - **Priority:** :three:
 - **As a** project manager,<br/> **I want** the process boxes in the behavioral diagrams to have matching implementation diagrams,<br/> **so I can** understand how the project handles each of its flows.
 - **It must:**
 - **Acceptance criteria:**
   * [ ] Each purple process box had an associated implementation diagram explaining it
   * [ ] Process boxes and implementation diagrams shared the same names 

---
