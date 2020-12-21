# This Page is DRAFT and needs SERIOUS REVIEW

# Dynamic Behaviour of the Multiuser Session (Driven by ALP)

If you need an overview about the topic, please visit the [WIKI HOME PAGE](https://github.com/christoph-v/spark/wiki).

The ALP has been outlined during a brainstorming in spring 2019 
([ALP Brainstorming](https://github.com/christoph-v/spark/tree/master/3rd-party-input/esdp-bs)).

A suggestion for a transport protocol to be used is given at [Transport via RTP](Transport-RTP-et-al)

## Definition of the MOOs (Modes of Operation)

We found the fact that models can contain Network Sensors for the calulation of simulation relevant values (states and events for MIDAS - Multiuser Interactivity Driven States and Events) and for the purpose of exchanging those states and events among scene instances.

We found that fact fact at the WIKI pages [Operational Paradigm](Operational-Paradigm) and [Improved Operational Paradigm (MMF)](Operational-Paradigm-MMF).

Now, when a model is contained in more than one scene instance, the model - and its contained Network Sensors - might act according to following modes of operation.

{| |+ Modes of Operation (as they are defined by the MibCore.x3d prototype of SrrTrains v0.01
|- ! Mode of Operation (MOO) !! Description                             !! Networking Behaviour 
|- | LOADED                  || Model has been loaded from the 3DWeb    || no traffic
|- | detached (initialized)  || Model has been initialized or detached  || no traffic             |}



![Modes of Operation (MOOs)](https://github.com/christoph-v/spark/blob/master/wiki-resources/figures/Dynamic-Behaviour.jpg)