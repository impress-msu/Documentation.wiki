
## Documentation
This repo is stand alone and can be made public. The repo itself acts as a location for files and diagrams, and its wiki (_the thing you are reading_) is for project-wide information.

## DroneAutomation
This repo is largely stand alone, but it will have mild interaction with the `NestServer`. It houses python scripts used to land a drone and get its position on the landing pad. The drone must make certain calls and interactions with the `NestServer` including sending its position so the server can determine if the drone is too close to the edge.

## NestApp
This repo used to be dependent on `NestServer`, but now it is functionally reliant on `NestMonitor` but it is minimally coupled. It contains multiple versions of an Android app that provides a UI for users to interact with the NEST. 

#### First version
The first version is radically different from the later versions, and it is tightly coupled with the API making it is not compatible with future versions of the `NestServer`.

#### Later versions
The later versions contain a very small and very lightweight webview wrapper. The app provides a clear and convenient way for users to access the `NestMonitor` webpage. It provides no other functionality. It is equivalent to going to a web browser and navigating to `<Nest IP>:<Monitor port>`.

The app is only coupled to `NestMonitor` for its port number and an API call. Otherwise the app behaves independently.

## NestServer
This repo serves as the central controller for the entire Nest system. It is highly dependent on the PLC.

The server exposes an API to interact with the hardware systems. The API includes: hardware statuses, opening/closing hardware systems, viewing camera feeds, viewing image/plot feed, and HTTP configurations. All interactions pass through safety checks and feature gating checks to ensure safe and desired hardware operation. Safety is a major concern given the number of strength of motors present in the Nest.

The server uses a helper class and hardware wrapper to interact with the PLC through a Selenium client, since the PLC exposes a webpage to control its internals the helper class can fake UI interactions to control the PLC remotely.

The server also houses a hardware wrapper for video feeds (from cameras and to output in-memory image files) and a helper class to visual plot the location of drones on the landing pads.

## NestMonitor
This repo serves as a UI wrapper for the `NestServer`. It is extremely tightly coupled with the `NestServer`.

The server provides a variety of webpages that can act independently allowing the client to make easily make API calls to the `NestServer`. 