
- [Purpose](#purpose)
  - [Consider terms carefully](#consider-terms-carefully)
- [Glossary](#glossary)
- [Template](#template)
  - [\<Name>](#name)
- [Examples](#examples)
  - [Android app](#android-app)
  - [Motor operations](#motor-operations)

## Purpose
This template is to outline the main objectives and restrictions for the project. The purpose is to explicitly identify project direction and help with explaining the problem domain. These goals are critical and should be outlined in this wiki.

Project goals must explain one of the following:
1) Impact: How the Nest software system will change the environment 
2) Constraint: A restriction on how the Nest software must operate  

All goals describe functionality of how the Nest software should alter the environnement or assumptions of how the environment alters the Nest software. If an item describes how two internal Nest software components interact, it is either unnecessary or should be analyzed for what external agent warrants such restriction. Many goals may require domain knowledge and long explanations to understand why it is desired or how it influences the software such as: drone flight operations, electrical wiring, or PLC controllers.

### Consider terms carefully
Goals and their descriptions must avoid ambiguous terms. All central concepts must be explained no matter how trivial. Even words as well understood as `computer` can become ambiguous when considering desktops, phones, Raspberry Pis, Arduinos, or PLCs. 

## Glossary
| Term | Definition |
| :-: | --- |
| Nest software | The services the Nest team develops and has full control over. |
| Environment | Anything not considered _Nest software_.<br/> _Ex. hardware, people, Linux, user written scripts_ |
| Name | Should descriptive name conveying the intent of the goal. |
| Agent | The _environmental_ entity interacting with the Nest software. |
| Goal | The desire of the agent. The goal's wording may sound odd, but it is important to consider what the agent is asking of the Nest software.

## Template
Replace all instances of `<Property>` items with their actual content.\

---
### \<Name>
- **Type:** \<`Impact` or `Constraint`>
- **Agent:** \<Agent>
- **The agent requires the Nest software to** \<Goal>
- **Glossary**:
  * **\<Key word>** - \<Basic definition>
- **Explanation:**
\<Detailed explanation>

---

<br/>

## Examples

---
### Android app
- **Type:** `Constraint`
- **Agent:** User
- **The agent requires the Nest software to** provide an installable stand-alone mobile app for Android for input and output.
- **Glossary**:
  * **Installable** - it must be able to be installed from an APK
  * **Stand-alone** - it must not be dependent on other applications on the device to operate
  * **Input and output** - able to invoke all functionality and receive all outgoing information available to users
  * **Android** - any device with Android OS 6.0 or newer
- **Explanation:**
The mobile app must be able to execute all user-facing operations and receive all user-facing data outputs. Use of the mobile Android device must not hinder or restrict how the user can use the Nest software. The client device is likely to be a tablet, but it must also be compatible with a phone. The mobile app may not be reliant on a browser such as a web page or portable web application. 

---
### Motor operations
- **Type:** `Impact`
- **Agent:** Nest trailer motors
- **The agent requires the Nest software to** invoke or power the motors to open or close the doors, roof, rail system, and lift system in a safe and consistent manner.
- **Glossary**:
   * **Nest trailer** - the two-axle tow trailer with custom hardware for Nest operation
   * **Doors** - the two loading doors on the end of the trailer
   * **Roof** - the sliding cover mounted to the top of the trailer
   * **Rail system** - the sliding rail and platform that extends along the floor of the trailer and out the doors
   * **Lift system** - the raising platform mounted under the roof and extends out of the roof
   * **Open** - an extended, lifted, or open position
   * **Closed** - a retracted, lowered, or closed position; the same used while storing the trailer 
   * **Safe** - no physical components will make contact with damaging force or damage the electrical system
   * **Consistent** - given the same physical configuration, the Nest software can achieve the same operation every time
- **Explanation:**
The Nest software has a central purpose of being able to control the state of the Nest trailer motors. It must be able to both open and close each motor system. Not every possible configuration must be supported, but there must exist at least one configuration where each motor system can achieve either state.
Configurations that would cause the motor systems to cause damage to either the physical or electrical components must be denied and prevented. The unacceptable configurations listed as follows: opening the rail with closed doors, closing doors with an open rail, opening the lift with a closed roof, closing the roof with an open lift.


---