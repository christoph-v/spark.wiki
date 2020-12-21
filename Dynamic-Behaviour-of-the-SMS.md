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


{| class="wikitable"
|+ style="caption-side:bottom; color:#e76700;"|Nahrungszusätze
|-
! style="color:green" | Fruits
! style="color:red" | Fats
|-
|Orange
|Butter
|-
|Brot
|Torte
|-
|Apfel
|Eis 
|}


![Modes of Operation (MOOs)](https://github.com/christoph-v/spark/blob/master/wiki-resources/figures/Dynamic-Behaviour.jpg)