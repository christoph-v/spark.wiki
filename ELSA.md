# Experimental Login Server Application (ELSA)

ELSA will be the first actual implementation of the S&P-ARK Project.

## Architecture

- We want to provide some APPs, written in HTML/CSS/JavaScript
- The APPs shall be distributed by a file sharing software
- Access to the APPs shall be controlled by the used file sharing software
- The APPs shall be executed directly from the local disk drive, using your favorite Web Browser
- They shall control data, voice and audio channels (WebRTC based)
- The APPs shall use a central "Login Server" (via http[s]) for the authorization of the WebRTC channels
- The "Login Server" shall be installed on the same server as the file sharing software
- The "Login Server" shall get an interface to the file sharing software, where it can update user specific configuration files for the APPs

Here missing: a nice picture of the architecture

## Use Cases

The first use cases to implement (follows an excerpt from the TODO List):

- Design of "Experimental Login Server Application (ELSA)"
  - Create Basic Use Case: Web Site "SOMA Test"
  - Create First Use Case: Experimental Login at ELSA, display avatar pic
  - Create Second Use Case: Experimental Simple Chat (ESC)
  - Create Third Use Case: WebRTC Based Experimental Private Call (unicast)

Puchberg, 2022-06-10