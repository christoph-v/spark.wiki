# This Page is DRAFT and needs SERIOUS REVIEW

# Dynamic Behaviour of the Multiuser Session (Driven by ALP)

If you need an overview about the topic, please visit the [WIKI HOME PAGE](https://github.com/christoph-v/spark/wiki).

The ALP has been outlined during a brainstorming in spring 2019 
([ALP Brainstorming](https://github.com/christoph-v/spark/tree/master/3rd-party-input/esdp-bs)).

A suggestion for a transport protocol to be used is given at [Transport via RTP](Transport-RTP-et-al)

## Definition of the MOOs (Modes of Operation)

We found the fact that models can contain Network Sensors for the calulation of simulation relevant values (states and events for MIDAS - Multiuser Interactivity Driven Animation and Simulation) and for the purpose of exchanging those states and events among scene instances.

We found that fact at the WIKI pages [Operational Paradigm](Operational-Paradigm) and [Improved Operational Paradigm (MMF)](Operational-Paradigm-MMF).

Now, when a model is contained in more than one scene instance, the model - and its contained Network Sensors - might act according to following modes of operation.


{|
!Mode<br />of<br />Operation<br />(MOO)
!Description
!Networking<br />Behaviour 
|-
|LOADED
|Model<br />has<br />been<br />loaded<br />from<br />the<br />3DWeb
|no<br />traffic
|-
|detached<br />(initialized)
|Model<br />has<br />been<br />initialized<br />or<br />detached
|no<br />traffic
|}



![Modes of Operation (MOOs)](https://github.com/christoph-v/spark/blob/master/wiki-resources/figures/Dynamic-Behaviour.jpg)