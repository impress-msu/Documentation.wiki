# Welcome to IMRPESS MSU's Documentation Wiki!

This repository's wiki serves as the NEST project-wide wiki for Mississippi State University's IMPRESS Lab. This should serve as the first stop to understanding the organization's reposititories, and it outlines the large scale purpose and requirements of the NEST project at large.\
If any discrepancy is found between this wiki and a repo's ReadMe, the repo's local documentation takes precedence.\
~~To see the documentation in a webview, go to the GitHub page [here](https://impress-msu.github.io/).~~**Deprecated**

\
Goals of this wiki:
* General
  * Describe the purpose of the NEST project
  * List project requirements
  * Describe documents found in the Documentation repo
* Repos
  * Describe each repository within IMPRESS lab
  * List requirements for each repo
  * List relevant online resources or previous implementers' contacts

\
Currently active repositories include:
* **NestServer**: Manages all interactions to the NEST hardware through an exposed API
* **DroneAutomation**: Various scripts to control drone liftoff, flight, landing, data upload, and battery exchanging
* **NestApp**: Native android app to interface with the server in the NEST
* **NestMonitor**: Web server that provides a UI that calls the NestServer's API 
* **Documentation**: Collection of documents, diagrams, and images related to NEST

\
Deprecated or retired repositories include:
* UDP_Server: First attempt to provide a client facing API using UDP
* UDP_Server_PyQt5: Second attempt to use a client facing API along with a UI