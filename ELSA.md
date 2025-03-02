# Experimental Login Server Application (ELSA)

ELSA will be the first actual implementation of the DIGITS / S&P-ARK / ALPES Project, together with the SOMA APP.

>Note (2025-03-02): Currently, the DIGITS / S&P-ARK / ALPES project is in state "on hold"

- ALPES = Application Layer Protocol, Experimental Setup
- SOMA = Simple OwnCloud Based Management of Associations

## Architecture

- We want to provide some APPs, written in HTML/CSS/JavaScript
- The APPs shall be distributed by a file sharing software (we chose Nextcloud - [https://nextcloud.com](https://nextcloud.com))
- Access to the APPs shall be controlled by the file sharing software
- The APPs shall be executed directly from the local disk drive, using your favorite Web Browser
- They shall control data, audio and video peer connections (WebRTC based)
- The APPs shall use a central "Login Server" (via http[s]) for the authorization of the WebRTC connections
- The "Login Server" shall be installed on the same server as the file sharing software
- The "Login Server" shall get an interface to the file sharing software, where it can update user specific configuration files for the APPs

![Architecture of ALPES/ELSA](https://github.com/christoph-v/spark/blob/master/wiki-resources/figures/ELSA-Architecture.jpg)

## Use Cases

The first use cases to implement (follows an excerpt from the TODO List):

- Design of "Experimental Login Server Application (ELSA)"
  - Create Basic Use Case: Web Site "SOMA Test"
  - Create First Use Case: Experimental Login at ELSA, display avatar pic
  - Create Second Use Case: Experimental Simple Chat (ESC)
  - Create Third Use Case: WebRTC Based Experimental Private Call (unicast)

Vienna, 2025-03-02