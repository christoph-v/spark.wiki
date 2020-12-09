# Transport of the ALP via RTP and other Protocols

When thinking about the transport of the ALP over one of several transport architectures,

## Some transport protocols

come to ones mind:

### General Transport Protocols *)
carry any data
* UDP - User Datagram Protocol (RFC 768 - STD 6)
* TCP - Transmission Control Protocol (RFC 793 - STD 7)
* SCTP - Stream Control Transmission Protocol (RFC 4960 - proposed standard)
* ......
### Protocols for Session Control, Messaging and Presence *)
can carry discrete user data in addition to call setup and maintenance
* SIP - Session Initiation Protocol (RFC 3261 - proposed standard)
* XMPP - Extensible Messaging and Presence Protocol (RFC 6120 - proposed standard)
* RTSP - Real-Time Streaming Protocol Version 2.0 (RFC 7826 - proposed standard)
* ......
### Protocols for the Media Plane *)
carry continuous or discrete media data
* MSRP - Message Session Relay Protcol (RFC 4975 - proposed standard)
* RTP/RTCP - A Transport Protocol for Real-Time Applications (RFC 3550 - STD 64)
* ......
### Architectures *)
* 3GPP IMS Architecture (ETSI TS 123 228)
* 3GPP Mission Critical Networks (ETSI TS 123 280)
* ......

*) Hints for further items on these lists are gladly accepted.

**This Wiki Page describes the transport of the ALP over RTP/SCTP in the Media Plane**.

The 3GPP IMS Architecture is taken as background and the SIP Protocol is taken as background, if topics are encountered that affect Session Control or the Architecture.

## Multimedia Session, RTP Session, Multiuser Session

Citing RFC 3550

[...]Multimedia session: A set of concurrent RTP sessions among a
      common group of participants.  For example, a videoconference
      (which is a multimedia session) may contain an audio RTP session
      and a video RTP session.

   RTP session: An association among a set of participants
      communicating with RTP. A participant may be involved in multiple
      RTP sessions at the same time.  In a multimedia session, each
      medium is typically carried in a separate RTP session with its own
      RTCP packets unless the the encoding itself multiplexes multiple
      media into a single data stream.[...]

