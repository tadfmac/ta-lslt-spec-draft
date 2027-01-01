---
title: "ta-lslt: Loosely Synchronized Leaderless Timelines"
abbrev: "ta-lslt"
category: exp
docname: draft-kodama-talslt-01
submissiontype: independent
ipr: trust200902
v: 3
date: 2027-01-01
keyword:
  - timeline
  - clock synchronization
  - leaderless
  - show control
  - tempo
author:
  -
    fullname: "Hideyuki Kodama"
    organization: "TripArts Music"
    email: "tadfmac@gmail.com"

normative:
  RFC768:
  RFC1112:
  COBS:
    title: "Consistent Overhead Byte Stuffing"
    author:
      - name: S. Cheshire
      - name: M. Baker
    date: 1999
    seriesinfo:
      "IEEE/ACM": "Transactions on Networking, vol. 7, no. 2, pp. 159-172"
  MIDI:
    title: "MIDI 1.0 Detailed Specification"
    author:
      org: MIDI Association
    date: 1996
    target: https://midi.org/midi-1-0-detailed-specification

informative:
  RFC5905:
  RFC2365:
  RFC3307:
  RFC4291:
  RFC5148:
  RFC6335:
  RFC6973:
  RFC7272:
  RFC7942:
  RFC7787:
  RFC8085:
  RFC9119:
  TALINK:
    title: "ta-link: A Low-Latency Connectionless Transport for Short-Range Radio Links"
    author:
      - name: Hideyuki Kodama
    date: 2026-12-31
    seriesinfo:
      Internet-Draft: draft-kodama-talink-00
    target: https://datatracker.ietf.org/doc/html/draft-kodama-talink-00
  BRIDGE:
    title: "Bridges Between ta-lslt and Other Systems"
    author:
      - name: Hideyuki Kodama
    date: 2027-01-01
    seriesinfo:
      Internet-Draft: draft-kodama-talslt-bridge-00
    target: https://datatracker.ietf.org/doc/html/draft-kodama-talslt-bridge-00
  IEEE1588:
    title: "IEEE Standard for a Precision Clock Synchronization Protocol for Networked Measurement and Control Systems"
    author:
      org: IEEE
    date: 2020
    seriesinfo:
      IEEE Std: 1588-2019
  IEEE802.1AS:
    title: "IEEE Standard for Local and Metropolitan Area Networks--Timing and Synchronization for Time-Sensitive Applications"
    author:
      org: IEEE
    date: 2020
    seriesinfo:
      IEEE Std: 802.1AS-2020
  GTSP:
    title: "Gradient Clock Synchronization in Wireless Sensor Networks"
    author:
      - name: P. Sommer
      - name: R. Wattenhofer
    date: 2009
    seriesinfo:
      "ACM/IEEE": "IPSN 2009, pp. 37-48"
  PISYNC:
    title: "Proportional-Integral Clock Synchronization in Wireless Sensor Networks"
    author:
      - name: K. S. Yildirim
      - name: R. Carli
      - name: L. Schenato
    date: 2014
    seriesinfo:
      "arXiv": "1410.8176"
  DVB-CSS:
    title: "Digital Video Broadcasting (DVB); Companion Screens and Streams; Part 2: Content Identification and Media Synchronization"
    author:
      org: ETSI
    date: 2022-01
    seriesinfo:
      ETSI TS: "103 286-2 V1.3.1"
  TIMING:
    title: "Timing Object"
    author:
      org: W3C Multi-Device Timing Community Group
    date: 2024-12
    target: https://www.w3.org/community/reports/webtiming/CG-FINAL-timingobject-20241203/
  LINK:
    title: "Ableton Link - A technology to synchronize music software"
    author:
      - name: F. Goltz
    date: 2018
    seriesinfo:
      "Linux Audio Conference": "2018"
    target: https://lac.linuxaudio.org/2018/pdf/42-paper.pdf
  ESPNOW:
    title: "ESP-NOW"
    author:
      org: Espressif Systems
    target: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/network/esp_now.html
  FTSP:
    title: "The Flooding Time Synchronization Protocol"
    author:
      - name: M. Maroti
      - name: B. Kusy
      - name: G. Simon
      - name: A. Ledeczi
    date: 2004
    seriesinfo:
      "ACM": "SenSys 2004, pp. 39-49"

--- abstract

This document specifies ta-lslt, a small protocol with which a group
of nearby devices shares one time base and any number of timelines on that
time base, without a leader, a server, or an infrastructure network.  A
timeline states which position is reached at which shared time and at
which speed it advances, together with at most one change that takes
effect at a stated time.  Any device can change a timeline, and
devices that were separated return to one time base and one state when they
can communicate again.  The protocol does not depend on a particular
lower layer; this document defines its use over UDP, over
serial lines and MIDI connections between two devices, and over simple radio systems.  It defines no encryption or authentication.

--- middle

# Introduction

Devices that play sound, light, images, or movement together need to
agree on how far the performance has progressed.  Within one kind of network there are good
solutions for this: many of them exist for IP networks, some for particular radio
systems.  In practice, however, the devices of one performance
are often connected in different ways: software on computers in an IP network, a device on
a USB cable, small battery-powered devices on a radio link that knows
nothing of IP.  Each of these networks can keep its own devices together, but not
all of them as one.

ta-lslt lets devices on different kinds of local networks share one
time base and timelines.  It makes few demands on a network: messages of about a hundred
octets that pass in both directions ({{lower}}).  A cable between two
devices is enough, as is Ethernet, Wi-Fi, or a simple radio link.  A device that is
attached to two networks connects them without being configured for it
or having a special role.

There is no leader and no server, because with several networks there is no device
that all others can be expected to reach, and any connection between them can fail.
The protocol handles three things only:

* agreeing on the current time,
* agreeing on how far each timeline has progressed, its position, and
* agreeing on a change that will happen at a stated time.

In this document, a position is never a place in space.  It is a point on a timeline, for example an
elapsed time or a number of musical beats.  What a position means, and what a device does when a position is
reached, is up to the application.  The protocol carries no audio,
video, lighting levels, or device control.

The shared time base counts microseconds from a start that has no meaning.  It is
not the time of day: devices do not know what time it is, and do not need to.  ta-lslt does not replace
protocols such as NTP that set clocks to the time of day, and can be used together with them.

Examples of use are installations in which sound and lighting in
several rooms follow separate timelines, musical devices that share a
tempo, and unattended exhibits that repeat a programme.

Anyone may implement this specification without fee or membership.
The author does not assert any patent rights against implementations
of this specification.

## Scope {#scope}

ta-lslt is meant for one place, such as a room, a stage, or a building.  It is not meant
for wide-area networks.

It connects devices, not the parts of a device.  What matters is not the kind of
connection but what is at its ends: each has its own clock, and each is
started, stopped, and fails independently.  Such devices can use any connection that
meets {{lower}}.  This includes an asynchronous serial line (UART), where each end
relies on its own clock.

Buses such as I2C and SPI are not considered.  On them, one side supplies the clock for the transfer and
decides when the other may speak, so there is little to agree on, and a
device cannot send at its own pace.  They usually connect the parts of one product, which is one device
in the sense of this document.  How time is distributed inside a device is not covered here.

## Recovery Before Prevention {#recovery}

Devices lose contact, restart, and occasionally hold wrong data.
ta-lslt does not try to prevent every temporary disagreement.  Its
design goal is this:

> Whatever state the devices are in, once they can communicate with
> each other they return to one time base and one state for each timeline,
> without a restart or any action by a person.

This goal has the highest priority, but it is not the only one.  The
shared time base also has to be accurate enough for its purpose, so that
sound, light, and movement from different devices appear together.
{{clock}} therefore contains rules that keep the difference between devices
small.  Where the two goals conflict, returning to agreement comes
first: a device does not refuse to come together in order to protect its accuracy.

Some errors cannot be repaired.  If the contents of a timeline were damaged and the
damaged state is the newest one, all devices use the damaged state until
the next change.  The goal of returning to agreement does not cover devices that can only be heard or only hear, nor a
device whose fault keeps producing new errors.

## Relation to Existing Work {#related}

The parts of this protocol are well known.  What the author has not
found in an openly specified form is their combination in a protocol that
connects different kinds of local networks, needs no leader, and does not depend on IP.

* Ableton Link {{LINK}} is the closest relative.  It shares tempo, beat, and
  start and stop among applications on an IP network without a leader,
  describes the common state as a linear relation between time and
  beats, and lets every participant change it.  ta-lslt differs in that it has any number of
  timelines, changes that are agreed on before they take effect, a
  method of synchronization without requests and responses, and
  no dependence on IP.
* The generalized PTP of {{IEEE802.1AS}} passes a clock across different media, such as
  Ethernet and Wi-Fi.  It requires support for it in every network bridge on the way, and
  one device, the grandmaster, provides the time.  It does not describe timelines.
* NTP {{RFC5905}} and PTP {{IEEE1588}} synchronize clocks.  They do not
  describe timelines.  Synchronization Method 1 uses the calculation of NTP; as in
  the symmetric mode of NTP, both sides send at their own
  pace and each computes the difference by itself.
* Clock synchronization in sensor networks without a leader, by small
  corrections towards the neighbours, is described in {{GTSP}} and {{PISYNC}};
  the latter also learns the oscillator rate from the
  corrections.  FTSP {{FTSP}} uses an elected root instead.
* {{DVB-CSS}} describes a timeline by a relation between a clock and a
  content position with a speed, and allows several timelines.  A
  television acts as the server.
* {{RFC7272}} aligns media playout across receivers of RTP streams.  A
  coordinator collects reports and returns settings.
* The Timing Object {{TIMING}} describes a timeline by a position, a
  velocity, an acceleration, and a time.  It does not define a protocol
  between devices.
* DNCP {{RFC7787}} passes the age of a state along with it, as
  {{forget}} does.

## Requirements Language

{::boilerplate bcp14-tagged}

## Terminology

Device:
: One participant ({{scope}}).  It has a Device Number.

Local clock:
: A clock of the device that runs continuously, counts microseconds,
  and is never adjusted.  Its starting value is arbitrary.

Shared time base:
: The count of elapsed time that joined devices agree on, in microseconds.  Its zero is
  arbitrary, and it is not related to the time of day.  A shared time is a point on it.

Precedence:
: A random number that belongs to a shared time base.  It decides which of
  two time bases is kept when their devices meet.

Joined:
: Having a shared time base.

Group:
: The devices that are configured with the same Group Name.

Link:
: One attachment of a device to a lower layer.  A device can have more
  than one.

Position:
: A number that tells how far a timeline has progressed, counted in time, in musical beats, or in a unit defined by the
  application.  It is not a place in space.

Timeline:
: A position that depends on the shared time base, identified by a Timeline
  Number.

Segment:
: A start time, the position at that time, and a rate.

Following:
: A device follows a timeline when its application has asked for it.

Bridge:
: A device that connects its group with another link or with another system ({{bridges}}).

Keeping:
: Holding the state of a timeline that the device does not follow, in
  order to pass it on.

# Requirements on the Lower Layer {#lower}

The lower layer delivers a message of up to 140 octets to the devices
that can hear the sender, with its exact length.  Messages can be lost,
repeated, or reordered.

* A device MUST be able to record the value of its local clock close to the
  time at which a message is sent and the time at which it arrives.
  Any variation between the recorded and the real time reduces accuracy.
* Delays in the two directions between two devices should be similar.
  Half of any constant difference remains as an error that the
  protocol cannot detect.
* Messages have to pass in both directions, not necessarily between all
  pairs of devices.

# Message Format {#format}

## Conventions

All integers are sent most significant octet first.  Signed integers
use two's complement.  Times are in microseconds and are signed; times on the shared time base can be
negative, for example after {{merge}}.  Additions to times are made modulo 2^64.  One lower-layer
message carries exactly one ta-lslt message.  Reserved bits and octets
are sent as zero and ignored on receipt.

## Common Header {#header}

| Offset | Size | Field |
|---|---|---|
| 0 | 3 | Organization: identifier of the organization that assigns the Protocol Number |
| 3 | 1 | Protocol Number: 0x02 |
| 4 | 1 | Version: 0x01 |
| 5 | 1 | Type: 1 = ANNOUNCE, 2 = TIMELINE |
| 6 | 1 | Flags |
| 7 | 1 | Synchronization Method: 1 = the method of {{clock}} |
| 8 | 16 | Group Name ({{group}}), padded with zero octets |
{: #tab-header title="Common header"}

Organization is EA:2D:31, a Company ID assigned by the IEEE Registration
Authority.  The first four octets are the same over every
lower layer, so that ta-lslt messages can be told apart from others
wherever they appear.

Flags:

| Bit | Name | Meaning |
|---|---|---|
| 0x01 | INVITE | The sender is inviting devices to its group ({{group}}) |
| 0x02 | NEXT | A TIMELINE message contains a next segment |
{: #tab-flags title="Flags"}

A receiver MUST discard a message if the Organization, Protocol Number,
or Version is not the one given here, if the Type is unknown, if the
Synchronization Method is not the one it uses, if the Group Name differs from its
own, if the message is too short for its contents, or if a Device Number of the sender, a
Timeline Number, or a Decision Time in it is 0.  Octets after the last segment of a TIMELINE message are ignored.

## ANNOUNCE {#announce}

| Offset | Size | Field |
|---|---|---|
| 24 | 8 | Precedence of the shared time base; 0 if the sender has not joined |
| 32 | 8 | Device Number |
| 40 | 4 | Boot Number |
| 44 | 4 | Sequence Number |
| 48 | 1 | Record Count n |
| 49 | 3 | Reserved |
| 52 | 8 | Send Time: local clock of the sender, see {{sending}} |
| 60 | 8 | Offset (signed): shared time base minus local clock of the sender, at the Send Time; 0 if it has not joined |
| 68 | 24 n | Records |
| 68 + 24 n | | Options |
{: #tab-announce title="ANNOUNCE"}

Each record describes the last ANNOUNCE message received from another
device on the same link:

| Offset | Size | Field |
|---|---|---|
| 0 | 8 | Device Number of that device |
| 8 | 4 | Boot Number in that message |
| 12 | 4 | Sequence Number of that message |
| 16 | 8 | Receive Time: local clock of the sender of the record |
{: #tab-record title="Record"}

A record is a report of what was received.  It does not ask the other device to
send anything, and it does not change when or how often that device
sends.

An option is a type octet, a length octet, and that many octets of
contents.  This version defines no options.  Type 1 is reserved.  A
receiver MUST skip options that it does not know, and MUST discard the
message if an option extends beyond its end.

The Device Number is a random number that the device chooses, at each
start or once; it is not an address.  It MUST NOT be 0.  A device ignores ANNOUNCE messages with its own
Device Number; it can hear itself, for example if two of its links lead to the same network.  The Boot
Number MUST change at each restart of the device and MUST differ between its links.
The Sequence Number starts at 1 and increases by one with each ANNOUNCE
message on the link.

## TIMELINE {#timeline-msg}

| Offset | Size | Field |
|---|---|---|
| 24 | 8 | Precedence of the shared time base |
| 32 | 8 | Send Time (signed): shared time base at the time defined in {{sending}} |
| 40 | 4 | Timeline Number, not 0 |
| 44 | 4 | Run |
| 48 | 8 | Decision Time (signed): shared time base, not 0 |
| 56 | 8 | Decider: Device Number |
| 64 | 1 | Unit of the position |
| 65 | 1 | Reserved |
| 66 | 2 | Follower Age, in seconds |
| 68 | 20 | Current segment |
| 88 | 20 | Next segment; present only if NEXT is set |
{: #tab-timeline title="TIMELINE"}

A segment consists of:

| Offset | Size | Field |
|---|---|---|
| 0 | 8 | Start Time (signed): shared time base |
| 8 | 8 | Position at the Start Time (signed) |
| 16 | 4 | Rate (signed): change of position per microsecond, times 65536 |
{: #tab-segment title="Segment"}

| Unit | Meaning |
|---|---|
| 0 | Defined by the application |
| 1 | Microseconds |
| 2 | Millionths of a quarter note |
{: #tab-unit title="Units"}

A receiver treats other values of Unit like 0 and passes them on
unchanged.  Follower Age is explained in {{forget}}.

# Groups {#group}

Devices act together only if their Group Names are equal in all 16
octets.  A Group Name consists of 1 to 16 octets, in UTF-8 if it is text.  They are compared as they are,
without normalization.  A longer name MUST be rejected, not shortened.  There is no default name: a device whose name is not
configured sends nothing and accepts nothing, unless a person has asked it to take a name as described below.  Two groups can therefore
operate in the same place without affecting each other, except that
they share the capacity of the lower layer.

To add a device without typing the name, a person can make a member
send all messages with INVITE set and make the new device listen.  The new
device takes the name from messages with INVITE set, but not before 3 seconds have passed since the first one.  If it sees two
different names with INVITE set, it MUST NOT choose either and SHOULD
report this.  A device MUST NOT take a name unless a person has
asked it to.

The name separates groups.  It is not a secret and gives no protection
({{security}}).

# Synchronization Method 1 {#clock}

This section defines how devices agree on the shared time base.  Other
methods can be defined later.  All devices of a group MUST use the
same method.

There is no reference device.  Every device sends ANNOUNCE messages at
its own pace and adjusts itself using the messages it hears.  A
device MUST NOT send an ANNOUNCE message in response to the arrival of
a message, and does not repeat one that was not received.

## Sending {#sending}

A device sends one ANNOUNCE message about every second on each link,
with a random variation of +/- 50 ms, whether it has joined or not.

The message SHOULD contain up to three records.  If more devices
have been heard within the last 20 seconds, the device takes them in turn.
Records and Sequence Numbers are kept separately for each link; the
shared time base and the timelines are common to all links.

Send Time is the time at which the sender expects the message to leave.
There is usually a delay between writing a message and its actual
transmission, and it differs between kinds of devices; half of the
difference between two devices would remain as an error.  An implementation
SHOULD therefore add a fixed value for its kind of device to the time at which it
writes the message.  The value is determined once, when the implementation is made for that
kind of device, and is not adjusted in operation.  It should be close to the shortest delays that occur: a value
that is too large makes the total of {{measure}} negative, and the measurement is lost.

## Joining {#join}

A device that starts has not joined.  It listens for 3 seconds, while
sending ANNOUNCE messages with Precedence 0.

* If it obtains a measurement ({{measure}}) with a joined device,
  it takes over the shared time base computed from that measurement, and its
  Precedence.
* If it has heard no joined device within the last 3 seconds, it
  creates a shared time base that starts at 0, and chooses a random Precedence between 1 and
  2^63.

~~~
A (joined, Precedence 7)               B (just started)
|                                      |
|<------- ANNOUNCE b1, Prec. 0 --------|  no record of A
|                                      |
|-------- ANNOUNCE a52, Prec. 7 ------>|  with a record of b1
|                                      |  B measures and joins:
|                                      |  time base of A, Prec. 7
|<------- ANNOUNCE b2, Prec. 7 --------|  with a record of a52
|  A measures                          |
|                                      |
|-------- TIMELINE, Prec. 7 ---------->|  B now uses it
|                                      |
~~~
{: #fig-join title="A Device Joins"}

{{fig-join}} shows a device that starts near a joined one.  The letters and numbers, such as b1, stand for the sender and its Sequence Number.  Every device sends at its
own pace, so the messages can also come in another order.  Before it has joined, B discards TIMELINE messages.

A device that restarts does the same and does not need to remember
anything.

A shared time base of 10^18 or more in magnitude, or a Precedence above
2^64 - 2^40, is impossible.  A device that finds itself with such a value MUST act as if it had
just started, and a device MUST ignore ANNOUNCE messages with such
values; this includes its records, and the sender does not count as a joined device.  The shared time base of the sender is its Send Time plus its Offset.
Acting as if it had just started means that the device has not joined, holds no timelines, and listens again for 3 seconds.  It
still follows the same timelines.  It can keep its Boot Number and continue its Sequence Numbers.

## Measuring {#measure}

Device A can compare its clock with device B when it receives an
ANNOUNCE message from B that contains a record of one of A's own
messages.  Let

* t1 be the Send Time that A wrote in its message,
* t2 be the Receive Time in B's record of it,
* t3 be the Send Time in B's message, and
* t4 be the local clock of A when B's message arrived.

Then

~~~
total  = (t2 - t1) + (t4 - t3)
diff   = ((t2 - t1) - (t4 - t3)) / 2    local clock of B minus A
error  = diff + Offset(B) - Offset(A)   shared time base of B minus A
~~~

Offset(B) is the one in B's message, and Offset(A) is the one of A at t4.

~~~
A                                      B
|                                      |
t1 ------- ANNOUNCE a1 --------------->t2
|                                      |
|            (up to about 1 s: B sends at its own pace)
|                                      |
t4 <------ ANNOUNCE b1 ----------------t3
|          record: a1 arrived at t2    |
|                                      |
A computes total, diff, and error      |
~~~
{: #fig-measure title="A Measurement"}

{{fig-measure}} shows where the four times are taken.  The message from B is not a reply; it is the next one that B sends anyway.  The time between t2 and t3 does not matter, because it is not part of the total.

A MUST ignore the record unless its Boot Number and Sequence Number
match a message that A sent on this link since its last start and
within the last 20 seconds.  It can use the same message of its own again if B reports it again, although the
error of the oscillators grows with the time since t1.  A MUST ignore an ANNOUNCE message with the
same Boot Number and a Sequence Number that is not newer than the last
one that it accepted from that device, unless it has accepted none from that device for 3
seconds.  Ignored messages do not count as accepted: otherwise a device whose memory of the
Sequence Number is damaged would ignore the other device forever.

A MUST ignore a measurement whose total is negative or is not below the
limit for that device.  The limit:

* starts at 20 ms, or at twice the usual limit of the link if that is
  smaller;
* is doubled if no measurement was accepted from that device for 10
  seconds although records of messages from A arrived; the 10 seconds begin again each time; and
* is multiplied by 0.9 after each accepted measurement whose total is below half
  of the limit.  If the limit is above 20 ms and the total is below a sixteenth of it, a smaller factor can be used.

The limit is never smaller than 2 ms, also when it starts.  A smaller value found in memory is raised to 2 ms before it is used.

The usual limit of a link is a moving average, over the accepted measurements of
that link, of twice the total; how it is averaged is a local choice.

The limit has to be able to grow, because a fixed limit would keep
devices apart forever on a slow link.

A measurement with a device that has not joined, or that sends an impossible value, does not change the shared time base.

## Small Corrections {#small}

When A and B have the same Precedence and the error is small ({{step}}), A moves its shared time base towards that of B by

~~~
correction = error / 4 * weight            0.25 <= weight <= 1
~~~

and changes its shared time base by no more than 1 ms per second in total.  What was not used can be saved up, but to no more than 1 ms.  A
correction is applied at once, so the shared time can go back by up to 1 ms.  The advance by the rate compensation below is
not counted.
The same calculation is used for either sign of the error.
A does this for each device separately, when the measurement is made.

The weight is a local choice; 1 is always allowed.  It is RECOMMENDED to
use a larger weight for a measurement whose total is close to the
smallest recent total of the same device, and for a device whose errors
vary less.  The weight MUST NOT become smaller than 0.25, and
a device MUST NOT be excluded because its error is large; otherwise two
parts of a group can stay apart.

A device SHOULD also learn the rate error of its own oscillator from its
corrections.  Let c be a correction as it was applied, in milliseconds and with its sign.  With each correction, the device updates a rate
compensation R, in parts per million, which starts at 0:

~~~
R = R * 0.9999 + 20 * c
~~~

R is limited to the range from -60 to 60.

The shared time base then advances by 1 + R / 10^6 microseconds for each microsecond of the local clock.  This
keeps the time base close while the device is out of contact.

## Large Errors {#step}

An error is large if its magnitude exceeds both 3 ms and twice the
total of the measurement.  Devices with the same Precedence were aligned at
some time, so a large error between them means that the time base of at least one
has moved.  Which one is found by looking at what has changed, not at
the values of the time bases.

For this, a device remembers with which devices it was aligned, that is, had the same
Precedence and a small error, and what their Offset and Boot Number were at that time.  A device with another
Boot Number is not remembered, because its local clock has started anew.  As Boot Numbers differ between links, this is
remembered for each link.  Room for 64 devices is
RECOMMENDED.  If A finds a large error with B at the same Precedence:

* If A remembers B, and the Offset of B has changed by less than half of
  the error since then, B has not moved, so A has.  A sets its shared
  time base to that of B.  It keeps its timelines as they are, because
  their times were given on the time base to which it returns.
* Otherwise A does nothing and leaves the correction to B.
* If A has seen large errors at the same Precedence, with any devices taken together, for more than 5
  seconds, without a pause of more than 3 seconds between them, the case is not going to be
  resolved in this way.  A then adds a random number between 1 and 2^32 to its
  Precedence.  Its time base is now a different one, and {{merge}} applies.

Whenever A sets its time base or raises its Precedence, it forgets the rate
compensation and what it learned for the weights, because they may be the cause of
the error.

## Two Time Bases Meet {#merge}

If A obtains a measurement with a device B of a different Precedence,
the time base with the higher Precedence is kept:

* If the Precedence of B is higher, A takes over the shared time base of B and its
  Precedence.
* If it is lower, A does nothing.

This does not depend on which time base is ahead.  The Precedence is a property of a time base, not of a
network or a group.  Devices of one group therefore use each other's ANNOUNCE messages whatever
their Precedence is.  TIMELINE messages are used only at the same Precedence ({{tl-rx}}).

When A takes over another time base, let d be that time base minus its own.  It MUST add d to
all times in the timelines it holds, Decision Time and Start Times, so that
the positions continue unchanged.  The only exception is that A
remembers B, the error is large, and A finds, as in {{step}}, that A itself has moved; then it
MUST NOT add d.  If Decision Time becomes 0, it is set to 1.

When A adds d, it MUST forget with which devices it was aligned.  Its timelines are now given on the new
time base.  If it kept the old Offsets, a device that stayed near the old time base could later
make A return to it without adding d, and the positions in the whole group could then be wrong by the
difference of the two time bases.

~~~
A (Precedence 3)                       B (Precedence 9)
|                                      |
|-------- TIMELINE, Prec. 3 ---------->|  ignored
|<------- TIMELINE, Prec. 9 -----------|
|  ignored                             |
|-------- ANNOUNCE a1, Prec. 3 ------->|
|<------- ANNOUNCE b1, Prec. 9 --------|  with a record of a1
|  A measures: 9 is higher             |
|  takes over time base and Prec. 9    |
|  adds d to the times of its timelines|
|                                      |
|-------- ANNOUNCE a2, Prec. 9 ------->|  with a record of b1
|-------- TIMELINE, Prec. 9 ---------->|  used
|<------- TIMELINE, Prec. 9 -----------|
|  used                                |
~~~
{: #fig-merge title="Two Time Bases Meet"}

{{fig-merge}} shows two devices from groups that were separate.  The other devices of the group of A follow in the same way, one after another.  If both groups have
a timeline with the same number, the order of states ({{order}}) decides.

~~~
         A            D            C            E
 Prec.   3            3            7            9
         |<---------->|            |            |   aligned
         |            |            |            |
         |<---- ANNOUNCE, 7 -------|            |   A takes over 7,
         |  adds d1, forgets D     |            |
         |            |<----- ANNOUNCE, 9 ------|   D takes over 9,
         |            |  adds d2   |            |   d2 is small
         |            |            |            |
         |<-- ANN, 9--|            |            |   A takes over 9:
         |  adds d3                |            |   D is not known
~~~
{: #fig-three title="Three Time Bases Meet One After the Other"}

{{fig-three}} shows why A has to forget.  A and D were aligned.  A moves to the time base of C, and D to that of E, which happens to
be close to the old one.  When A hears D again, the Offset of D has hardly changed.  If A still remembered D, it would
conclude that only A itself has moved and would not add d3; its timelines, to which d1 was added, would be wrong by d1.

The measurements of the devices differ slightly, and so does d.  The same state then has slightly different times in each
device, and the order of states selects one of them for all.  This causes a few additional messages, and positions can change by
the size of the error.

## Remembering Other Devices {#peers}

A device can limit the number of devices it remembers on each link; at least 8 are
RECOMMENDED.  Two devices can only measure each other while each
remembers the other, so entries need to stay long enough.

If a device that is not remembered is heard and there is no room, the first of these rules that applies to an entry
decides whether it can be replaced:

1. If nothing was heard from its device for 5 seconds, it can be replaced.
2. If its limit ({{measure}}) is being raised, that is, records arrive but the last one was not accepted because of the limit, and it has been kept for less than 60 seconds, it cannot be replaced.
3. If it has no recent measurement, and at least one of the following is true, it can be replaced after it has been kept for 3 seconds:
   the new device or this device has not joined, the Precedence of these two differs, or the new device has sent a record of this device.
4. Otherwise it can be replaced after it has been kept for 10 seconds.

An entry to which rule 1 applies is replaced first, then those without a recent measurement, then the others; within each of these, the one that was kept
longest goes first.  If no entry can be replaced, the new device is not remembered for now.  A recent measurement is one made within about the last 8 seconds.

# Timelines {#timelines}

## State and Position

The state of a timeline consists of the Run, Decision Time, Decider,
Unit, the current segment, and optionally the next segment.  The state
is always sent and replaced as a whole.

The segment in effect at shared time t is the next segment if there is
one and t is not before its Start Time, and the current segment
otherwise.  The position is

~~~
position = Position + (t - Start Time) * Rate / 65536
~~~

A Rate of 65536 with Unit 1 is normal speed; 0 stops the timeline, and a
negative Rate runs it backwards.  A device that joins late or was out of
contact obtains the present position from the state alone.

## Order of States {#order}

Of two states of the same timeline, the one with the later Decision
Time is used.  If these are equal, the one with the higher Decider is
used.  If these are also equal, the remaining fields are compared as
numbers in the order Run, Unit, current segment, presence of a next
segment, next segment, each segment in the order of its fields; the higher
value is used.  All devices therefore select the same state.

## Changing a Timeline {#change}

Any joined device can change a timeline that it follows.  It creates a new state:

* The current segment is an unchanged copy of the segment in effect now, or, if the device
  has no state, a segment that starts now at position 0 with Rate 0.
* The next segment describes the change.  Its Start Time SHOULD be far enough
  in the future for the message to reach all devices; the application
  chooses it.
* The Decision Time is the present shared time, or, if the state being
  replaced has a Decision Time that is not earlier, that value plus one.
* The Decider is the Device Number.
* Run increases by one if the timeline starts anew, and stays the same
  if a running timeline is adjusted.  If the device has no state, Run is 1.

Unit applies to both segments.  To continue in another unit, an application uses another timeline, because
otherwise the current segment would be read in the new unit until the next one begins.

A pending next segment is replaced by the change.  An application that
changes a value continuously SHOULD combine changes, so that no more
than about ten states per second are created.

## Receiving {#tl-rx}

A device that has not joined discards TIMELINE messages.  A joined device
uses a TIMELINE message only if

1. the Precedence is its own,
2. the Send Time is not more than 3 ms ahead of and not more than 1 second
   behind its shared time base, and
3. the Decision Time is not more than 5 seconds ahead of its shared
   time base.

Whenever it sends an ANNOUNCE message, a device MUST apply the third
check to the states it holds and discard those that fail.  Without this, a damaged
state could remain in one device forever.

A state that is newer in the order of {{order}} replaces the one
held.  A state that is not held yet is stored if the device follows the
timeline or has room to keep it.

A message that fails one of these checks is not used for anything else, either.

## Following and Keeping {#keep}

The application selects the Timeline Numbers that the device follows
and can change them at any time.

A device SHOULD also keep timelines that it does not follow.  It passes
them on, which returns the state to a device that restarted and carries it to
devices that cannot hear each other.  If room is short, a followed
timeline takes the place of the kept one with the highest Follower Age.

A device SHOULD have room for all timelines of the group.  If the
devices between two followers have no room, and the followers cannot
hear each other, changes do not pass between them.

## Sending and Passing On {#relay}

TIMELINE messages are scheduled separately for each link.

After creating a state:
: The device sends it three times, 30 ms apart.

After receiving a newer state, or one that it did not hold:
: The device sends it on twice: at a random time 5 to 50 ms after receipt,
  and again 60 to 150 ms after the first time.  On its other links it sends the state
  three times, 30 ms apart, beginning at once.  A still newer state replaces what has not been
  sent yet.

After hearing an older state:
: The device sends its own state once after a random time of 3 to 100
  ms, unless it has sent it on this link within the last 300 ms or is going to send it there as described above.

At other times:
: The device sends one of the states it holds every 0.4 to 0.6 seconds.
  It chooses at random, and prefers those that it has not sent for
  long.  The choice of one device is independent of that of others.

~~~
  ms   A                      B                      C
       |                      |                      |
   0   |------ TIMELINE ----->|                      |
  20   |<----- TIMELINE ------|------ TIMELINE ----->|
  30   |------ TIMELINE ----->|                      |
  45   |                      |<----- TIMELINE ------|
  60   |------ TIMELINE ----->|                      |
 120   |<----- TIMELINE ------|------ TIMELINE ----->|
 145   |                      |<----- TIMELINE ------|
       |                      |                      |
 500   *                      *                      *
       the next segment takes effect in all devices
~~~
{: #fig-change title="A Change Reaches All Devices"}

{{fig-change}} shows an example in which A changes a timeline and C cannot hear A.  The Start Time of the next segment is 500 ms ahead.  A sends the state three times; B and C each pass it on twice, at random times.
Copies of a state that a device already holds cause nothing further.

~~~
A (holds the newer state S2)           C (still holds S1)
|                                      |
|<------- TIMELINE, S1 ----------------|  regular sending
|                                      |
|  waits 3 to 100 ms                   |
|-------- TIMELINE, S2 --------------->|  S2 replaces S1
|                                      |
|<------- TIMELINE, S2 ----------------|  C passes it on
|<------- TIMELINE, S2 ----------------|  and once more
|                                      |
~~~
{: #fig-return title="A Device Returns"}

{{fig-return}} shows a device C that was out of contact while the timeline was changed, and that has the same Precedence as A.  If A sends first, C has the newer state even earlier.  From S2, C calculates the present position,
also when the change has already taken effect.

What a device sends does not depend on how often it has heard the same
state from others.  The random times keep devices from sending together, as in
{{RFC5148}}.  The regular traffic of a device is about two messages per second on each link,
however many timelines there are.

## Forgetting {#forget}

Follower Age tells how long ago a device that follows the timeline was
heard.  A follower sends 0.  A device that keeps the timeline sends the time
since the last evidence of a follower, rounded up to the next
second, at least 1 and at most 65535.  When a device stops following, the time counts from then.  A receiver takes the smaller of its own age and
the received one, also if the message carries a state that it holds already.

A device MUST discard a timeline that it does not follow when its age
exceeds 600 seconds, and MUST NOT start to keep one whose received
Follower Age exceeds 600.  A device that follows the timeline uses the state whatever its age is.

Follower Age is a time.  It does not count how often a state was passed on, and
it is not used to decide whether two messages carry the same state or
whether to send a message.  Without the age, devices would hand a timeline that nobody
follows to each other forever.  Rounding up prevents the age from being reset by
passing it on.

A state that only one device holds is lost when that device
restarts.  If all devices restart, all states are lost.

# Interface to the Application {#interface}

An implementation provides at least the following.

* Configure the Group Name and start or stop.
* Follow or stop following a timeline.
* Change a timeline ({{change}}).
* Read the shared time, and whether the device has joined.
* Read the state and the present position of a timeline.
* Report that the state of a timeline changed or that the time base moved at
  once.
* Report the size of recent errors and the time since the last
  measurement.

The protocol determines the correct position.  Whether an output jumps
to it, approaches it gradually, or stops, how long it continues without
contact, and how its own output delay is taken into account are
decisions of the application.

Connections to systems that do not use ta-lslt are the subject of {{bridges}}.

# Use over Specific Lower Layers {#bindings}

## UDP {#over-udp}

Each UDP {{RFC768}} datagram carries one message.

* Messages are sent to a multicast group with a TTL or hop limit of 1.
  The groups are 239.255.76.84 for IPv4 {{RFC1112}} and ff12::9a4c:5354 for IPv6
  {{RFC4291}}.  They are taken from ranges that need no
  assignment: the IPv4 Local Scope {{RFC2365}}, and link-local transient addresses
  with a group ID in the range for dynamic allocation {{RFC3307}}.
* No port number has been assigned ({{iana}}).  Port 57684 is used for
  experiments only.  This number is in the range of dynamic ports, which must not be used to
  identify a service {{RFC6335}}, so products MUST NOT rely on it.  An implementation SHOULD allow
  the port to be configured; all devices of a group use the same one.
* An implementation MUST support IPv4 and MAY support IPv6.  IPv4 and IPv6 are separate
  links, as are different network interfaces.  A device that uses both connects devices that use only
  one of them.
* The receiving socket accepts datagrams sent to the group.  Messages
  are sent from a second socket.  A device discards its own messages by
  comparing the source address and port with those of its second socket.
* Each ANNOUNCE message, and each TIMELINE message with which a device
  sends a state that it has created, is additionally sent, with the same contents and also with a
  TTL or hop limit of 1, to the source address and port of each device of the
  same group heard on that link within the last 10 seconds, for up to 32 devices.
  It MUST NOT be sent to an address outside the network of the interface.
  These copies are accepted on the second socket.

The additional copies are needed because wireless access points commonly
hold multicast traffic until a beacon {{RFC9119}}; in measurements by the author, it
arrived after 0.1 seconds in the median and 0.2 seconds or more at worst.  The
copy that arrives first is used, the other is recognized as repeated.

A device MUST NOT send a datagram as a reply to a datagram.  The copies are
the same message at the same time to all known devices; none of them is
chosen as a partner, and none is expected to answer.

## Lines Between Two Devices {#over-line}

This applies to connections that carry a stream of octets in both directions
between two devices: asynchronous serial lines, and USB devices that appear as a serial port.

Each message is sent as one frame:

* a CRC-16 of the message is appended, most significant octet first (polynomial 0x1021, start value 0xFFFF, not
  reflected, no final exclusive-or);
* the result is encoded with Consistent Overhead Byte Stuffing {{COBS}}, which removes all zero octets; and
* one zero octet is sent before and one after it.

A receiver discards everything between two zero octets that is not a valid
frame.  One zero octet can end a frame and begin the next.  {{examples}} contains an example.  The line can therefore also carry other data, such as text, as long as it contains no zero octet.
The Receive Time is the arrival of the first octet of the frame, not of the last one,
because the transmission of a message can take several milliseconds on a slow line.

A device with several lines has one link for each.

## MIDI Connections Between Two Devices {#over-midi}

This applies to MIDI {{MIDI}} connections that work in both directions between two devices, such as USB-MIDI.  It is useful
where a program can use MIDI but not a serial port, as is often the case in web browsers.  A
connection in one direction only cannot be used, because the delay cannot be measured.

Each message is sent as one System Exclusive message:

* the octet 0xF0, the identifier 0x7D, and the octets 0x6C and 0x74;
* the message followed by its CRC-16, computed and appended as in {{over-line}}, in a form that
  uses only seven bits of each octet; and
* the octet 0xF7.

For the seven-bit form, the octets are divided into groups of seven; the last group can be shorter.  For
each group, one octet with the most significant bits of its members is sent first, and then the members with
their most significant bit set to 0.  In the first octet, bit 0 (the least significant one) belongs to the first member, bit 1 to the
second, and so on.  Bits without a member, and bit 7, are 0; a receiver ignores the bits without a member.

A receiver ignores System Exclusive messages that do not begin in this way, and those with a wrong
CRC.  The connection can also carry any other MIDI messages.  System Real-Time messages can appear
within a System Exclusive message and do not end it.
The Receive Time is the arrival of the first octet.  If the
operating system states the time of arrival, a device uses that time.

At 31250 bits per second, as on MIDI cables with 5-pin connectors, a TIMELINE message with 131 octets takes about 42 ms, and other messages have to wait for it.
Such a connection is better not shared with a performance.  The identifier 0x7D is for non-commercial use and is not suitable for products ({{open}}).

This use has no relation to MIDI Clock or MIDI Time Code.  Those tell a
receiver a tempo or a position, but not when they were sent, and they work in one direction.  A
bridge can convert them ({{bridges}}).

## Connectionless Radio {#over-radio}

Many simple radio systems can send a small message to all devices in range,
without a connection and without an access point.  A
message is sent as such a broadcast; its contents are exactly the ta-lslt message.
Acknowledgement and retransmission by the radio system are not needed.

Examples are ta-link {{TALINK}} and ESP-NOW {{ESPNOW}}.  If a system cannot carry 140 octets, a device sends fewer
records in ANNOUNCE messages.  A system has to carry at least 108
octets for TIMELINE messages.  All devices of a link have to use the same channel.

If other protocols use the same radio system, ta-lslt messages are told apart by the
first four octets.

## Other Lower Layers

Any lower layer that meets {{lower}} can be used.  Its specification
states how messages are delimited.  Where a lower layer
already identifies the protocol and its rules do not allow
the use of the first four octets, its specification can omit them.

# Bridges {#bridges}

A device with two or more links connects them.  Everything it has to do is described in the sections above:
it measures and corrects on every link ({{measure}}), and it passes timelines from one link to the others
({{relay}}).  It needs no configuration and no further rules.

A device can also connect a timeline to a system that does not use ta-lslt: the timeline follows that system, or that system follows the timeline.
To the group, such a bridge is a device like any other.  It uses the interface of {{interface}}, it changes timelines as in {{change}}, and
the other devices do not need to know about it.  Two rules apply:

* It MUST NOT adjust the shared time base to the other system.  Only the position of the timeline follows it.
* A timeline MUST NOT be configured to follow more than one other system.  Several bridges can let it follow the same one if they
  convert it in the same way.

Which systems these are, and how they are converted, is outside the scope of this document.  {{BRIDGE}} describes it for some common systems.

# Constants {#constants}

The values were chosen by simulation and by tests with few devices.  They may
change.

| Name | Value |
|---|---|
| Interval of ANNOUNCE | 1 s +/-  50 ms |
| Listening time after start | 3 s |
| Records per message | up to 3 |
| Validity of a measurement or record | 20 s |
| Limit of the total: initial, minimum | 20 ms, 2 ms |
| Time until the limit is doubled | 10 s |
| Share of the error corrected | 1/4 |
| Greatest correction | 1 ms per second |
| Large error | more than 3 ms and more than twice the total |
| Time until the Precedence is raised | 5 s |
| Greatest rate compensation | +/- 60 parts per million |
| Repetition after a change | 3 times, 30 ms apart |
| Devices remembered as aligned | 64 |
| Times a newer state is passed on | 2 |
| Regular interval of TIMELINE, per device and link | 0.4 to 0.6 s |
| Acceptance of Send Time | 3 ms ahead to 1 s behind |
| Acceptance of Decision Time | up to 5 s ahead |
| Forgetting | 600 s |
| Waiting for a second name with INVITE | 3 s |
{: #tab-constants title="Constants"}

# Implementation Status {#status}
{:removeInRFC="true"}

This section follows {{RFC7942}}.  There are two implementations by the author.  The second one, in Python, was
written from version 0.0.15 of this document alone, without access to the first, to find out where the text is not clear enough; its questions led to
version 0.0.16.  In a simulation, groups of 2 to 12 devices in which both implementations are mixed, on one or several networks, came together in
each of 35 runs, and the two gave the same results for 300 random sequences of valid and damaged messages.  Both pass the tests in {{tests}}.

The simulation of {{fig-three}} with the C core as of version 0.0.15 ended with wrong positions in 25 of 300 runs.  With the rule
added in version 0.0.16, this did not happen in 300 runs.

The first implementation is experimental.  It is a C core used unchanged in a
simulation, on microcontrollers over ta-link, and on two operating
systems over UDP.  It is the reference implementation, available at
<eref target="https://github.com/tadfmac/ta-lslt" brackets="angle"/> under the Apache
License 2.0; releases 0.0.4 and 0.0.5 implement this version.  Earlier versions, which were not published, could additionally use an option of ANNOUNCE
that this document does not define; the results marked with an asterisk
were obtained with them.  These releases do not have this option.

* Simulation with 3 to 40 devices, 10 percent loss, disconnection,
  restart, and damaged memory: all of 1100 runs returned to one time base and one state(*), after at
  most 27 seconds.  Without the option, the
  difference between devices was at most 0.4 ms with 5 devices and 1.7
  ms with 12 and with 40 devices, because the simulated lower layer sends a message 1
  ms after the recorded time on average.
* Simulation of a time base step of 3 seconds in one device, with 2 to 12
  devices: in all of 3800 runs the positions were correct afterwards(*).
* Simulation of two groups that meet, 1 to 20 devices each: in all of 480
  runs one time base remained, after at most 10 seconds, and the timelines of both groups kept their
  positions within 1 ms(*).
* Simulation of 40 devices that hear only 6 neighbours on each side, with 30
  timelines and no disconnection: changes reached all followers in 40 ms in the median and
  0.2 seconds at worst; about 180 TIMELINE messages per second in total.
* Three microcontrollers and a computer over ta-link, close together:
  changes arrived in 1.7 ms in the median.  After a time base step or damaged memory in one
  device, that device returned within 0.5 seconds and the time bases of the others did
  not move.  Differences were at most 0.25 ms(*).
* Three microcontrollers over ta-link, close together, without the
  option: 0.03 ms in the median and 0.3 ms at most.  Without the fixed value
  of {{sending}}, 0.05 to 0.1 ms in the median.
* Three networks as one: two programs on one computer and a single-board computer over UDP and Wi-Fi, a microcontroller on
  a USB port of the computer, and two more microcontrollers behind it over ESP-NOW, with the
  implementation without the option.  Differences between the wireless microcontrollers and a
  computer were 0.3 to 0.6 ms in the median and at most 0.9 ms.  When the time base of one microcontroller was moved and the memory
  of another was damaged, the time bases of the computers did not move.
* A computer connected by USB-MIDI to a microcontroller, from there over ESP-NOW to a second microcontroller, and from
  there by a serial line to another program on the same computer: the time bases of the two programs differed by 0.4 ms in the median and at
  most 0.6 ms.  After a restart of the first microcontroller the connection was
  used again without any action.
* Two computers through a wireless access point, two instances on
  each: differences of 0.3 to 0.8 ms in the median and at most 1.4 ms(*).
  Changes arrived in 3 to 8 ms.  With an earlier version and multicast
  only, the instances did not come together within 74 seconds.

Not implemented: taking a Group Name by INVITE, and random Device
Numbers (the microcontrollers use a hardware address).

Not tested: more than four devices on radio, larger distances,
congested channels, and MIDI connections other than USB.

# Security Considerations {#security}

This document defines no authentication, integrity protection, or
confidentiality.  Anyone who can send messages on the lower layer can
read the Group Name and can then change timelines, change the shared time base,
or keep a group from settling.  A single forged ANNOUNCE exchange with a high
Precedence can replace the time base of a whole group.

Where this is not acceptable, access to the lower layer has to be
restricted, for example by a protected wireless network with only
trusted devices.

A bridge to another system ({{bridges}}) can extend this to everyone who can send to that system.

Over UDP, forged source addresses can cause a device to send copies to
another host for 10 seconds.  The hop limit of 1 keeps these on the local network, and the
number of destinations is limited.  Traffic is low, but
the number of copies grows with the square of the number of devices;
{{RFC8085}} applies.

ta-lslt MUST NOT be used for functions on which the safety of people
depends, such as emergency stops or the release of moving machinery.
Messages can be lost, forged, or late, and the protocol gives no upper
bound for the time until devices agree.

# Privacy Considerations {#privacy}

Following {{RFC6973}}: Device Numbers and Group Names are visible to
anyone who can receive the messages.  A constant Device Number allows a device to be
recognized at another time and place.  Devices that people carry SHOULD
choose a new number at each start.  Group Names SHOULD NOT
contain personal information.

# IANA Considerations {#iana}

This document requests no action from IANA at present.  An application for a UDP port number from the range of User Ports, with a
service name, is being considered.  No multicast address is requested.  Protocol Number 0x02 is assigned by the holder of
the Organization identifier, not by IANA.

--- back

# Example Messages {#examples}

ANNOUNCE with one record, sent one second after its sender created the shared time base (92 octets):

~~~
ea 2d 31 02 01 01 00 01  62 65 6e 63 68 2d 30 31
00 00 00 00 00 00 00 00  08 91 19 a2 2a b3 3b 81
00 00 00 00 00 00 00 a1  55 66 77 01 00 00 00 02
01 00 00 00 00 00 00 00  00 4c 4b 40 ff ff ff ff
ff c2 f7 00 00 00 00 00  00 00 00 b2 55 66 77 01
00 00 00 01 00 00 00 00  00 16 e3 60
~~~

TIMELINE with a next segment: timeline 1 starts in 0.5 seconds at position 0 with normal speed (108 octets):

~~~
ea 2d 31 02 01 02 02 01  62 65 6e 63 68 2d 30 31
00 00 00 00 00 00 00 00  08 91 19 a2 2a b3 3b 81
00 00 00 00 00 16 e3 60  00 00 00 01 00 00 00 01
00 00 00 00 00 16 e3 60  00 00 00 00 00 00 00 a1
01 00 00 00 00 00 00 00  00 16 e3 60 00 00 00 00
00 00 00 00 00 00 00 00  00 00 00 00 00 1e 84 80
00 00 00 00 00 00 00 00  00 01 00 00
~~~

The ANNOUNCE message above as a frame on a serial line, as defined in {{over-line}} (97 octets):

~~~
00 07 ea 2d 31 02 01 01  0a 01 62 65 6e 63 68 2d
30 31 01 01 01 01 01 01  01 09 08 91 19 a2 2a b3
3b 81 01 01 01 01 01 01  06 a1 55 66 77 01 01 01
03 02 01 01 01 01 01 01  01 01 0b 4c 4b 40 ff ff
ff ff ff c2 f7 01 01 01  01 01 01 01 06 b2 55 66
77 01 01 01 02 01 01 01  01 01 06 16 e3 60 ff bf
00
~~~

The TIMELINE message above as a System Exclusive message, as defined in {{over-midi}} (131 octets):

~~~
f0 7d 6c 74 01 6a 2d 31  02 01 02 02 00 01 62 65
6e 63 68 2d 00 30 31 00  00 00 00 00 50 00 00 00
08 11 19 22 0a 2a 33 3b  01 00 00 00 08 00 00 16
63 60 00 00 00 00 01 00  00 00 01 00 20 00 00 00
00 16 63 60 00 00 00 00  00 00 00 00 01 21 01 00
00 00 00 00 10 00 00 00  16 63 60 00 00 00 00 00
00 00 00 00 00 00 00 00  00 00 00 00 18 00 00 1e
04 00 00 00 00 00 00 00  00 00 00 00 08 01 00 00
1f 2b f7
~~~

# Tests of an Implementation {#tests}

These tests are derived from the rules in this document and add no new ones.  If a test and the text differ, the text is correct.

## How to Read the Tests {#tests-read}

Each test begins with the start of the device under test, A, whose local clock then shows 0.  A follows the timelines T1 and T2.  The Device Numbers of A, B, C, D, and E are
0xA1, 0xB2, 0xC3, 0xD4, and 0xE5.  Except in the last test, A has one link.

Each line begins with the local clock of A, in seconds.  A line without a time belongs to the same time as the one before.  What follows is one of these:

* "B: Prec. 5, base +100": A receives an ANNOUNCE message from B.  "base" is the shared time base of B minus the local clock of A, in seconds.  The local clocks of the
  other devices can have any fixed difference from that of A.  The message contains a record of the last ANNOUNCE message of A.
  The delay is 0.5 ms in each direction, so that the total is 1 ms, unless another total is given.
* "B: T1 ...": A receives a TIMELINE message from B.  The values are the Precedence, Decision Time, and Run, and then the segments as (Start Time, Position, Rate).  Times are seconds of
  the shared time base, positions are seconds, and a Rate of 1 stands for 65536.  The Decider is the sender, the Unit is 1, Follower Age is 0, and Send Time is the present shared time, unless given.
* "do": an action of the application.
* "=": what is true for A afterwards.  "sends T1 n to m times within x" counts TIMELINE messages with this state from this time on.  One
  message more than {{relay}} requires is allowed, because the regular sending can fall in the same period.  "records: B 1 at 1.5" is a
  record of B with Sequence Number 1 and Receive Time 1.5.
* "1.5 to 10.5, every 1 s:" means that the next line is repeated at these times.

"base" is checked with a tolerance of 0.1 ms, and times with 1 ms.

## The Shared Time Base {#tests-clock}

<!-- tests:clock -->
~~~
C1: Nobody is heard: A creates a time base
   2.9  = not joined
   4.2  = joined, shared time between 0 and 1.3, Prec. from 1 to 2^63
~~~

~~~
C2: Joining; TIMELINE messages are discarded before
   1.5  B: Prec. 0, base +0
        = not joined
     2  B: T1 Prec. 5, decided 101, run 1, (101, 0, 1)
   2.1  B: Prec. 5, base +100
        = joined, Prec. 5, base +100
        = T1 none
~~~

~~~
C3: A joined device is heard, but no record arrives: A waits
     1  B: Prec. 5, base +100, no record
     3  B: Prec. 5, base +100, no record
     5  B: Prec. 5, base +100, no record
   5.5  = not joined
     6  B: Prec. 5, base +100
        = joined, Prec. 5, base +100
~~~

~~~
C4: Not used: a record of another start, a number that A did not
          send, a negative total, an impossible Precedence or time
          base, an option beyond the end, the Device Number of A
   1.5  B: Prec. 5, base +100
   2.5  C: Prec. 9, base +50, record with Boot Number + 64
   3.5  C: Prec. 9, base +50, record with Sequence Number + 5
   4.5  C: Prec. 9, base +50, total -1 ms
   5.5  C: Prec. 2^64 - 1, base +50
   6.5  C: Prec. 9, base +2000000000000
   7.5  C: Prec. 9, base +50, followed by 01 09 00
   8.5  C: Prec. 9, base +50, Device Number 0xA1
        = joined, Prec. 5, base +100
   9.5  C: Prec. 9, base +50, followed by 63 01 00
        = joined, Prec. 9, base +50
~~~

~~~
C5: The total is above the limit of 20 ms: accepted when the limit
          has grown
 1.5 to 10.5, every 1 s:
        B: Prec. 5, base +100, total 30 ms
        = not joined
 11.5 to 14.5, every 1 s:
        B: Prec. 5, base +100, total 30 ms
        = joined, Prec. 5, base +100
~~~

~~~
C6: Older Sequence Numbers are ignored, but not for more than 3
          seconds
   1.5  B: Prec. 5, base +100, Sequence Number 1000
   2.5  B: Prec. 9, base +50, Sequence Number 1000
   3.5  B: Prec. 9, base +50, Sequence Number 7
        = joined, Prec. 5, base +100
   4.6  B: Prec. 9, base +50, Sequence Number 8
        = joined, Prec. 9, base +50
~~~

~~~
C7: Small errors: a quarter of the error at most, and 1 ms per second
          at most
   1.5  B: Prec. 5, base +100
   3.5  B: Prec. 5, base +100.002
        = joined, Prec. 5, base between +100.0001 and +100.0006
 5.5 to 6.1, every 0.02 s:
        C: Prec. 5, base +100.003
        = joined, Prec. 5, base between +100.0007 and +100.0022
~~~

~~~
C8: The time base of B moves: A stays, and raises its Precedence
          after 5 seconds
 1.5 to 4.5, every 1 s:
        B: Prec. 5, base +100
 5.5 to 10.4, every 0.7 s:
        B: Prec. 5, base +107
        = joined, Prec. 5, base +100
 11.1 to 12.5, every 0.7 s:
        B: Prec. 5, base +107
        = joined, Prec. from 6 to 5 + 2^32, base +100
~~~

~~~
C9: Large errors with several devices are counted together
 1.5 to 4.5, every 1 s:
        B: Prec. 5, base +100
   5.5  C: Prec. 5, base +107
   7.5  D: Prec. 5, base +107
   9.5  E: Prec. 5, base +107
        = joined, Prec. 5, base +100
  11.5  C: Prec. 5, base +107
        = joined, Prec. from 6 to 5 + 2^32, base +100
~~~

~~~
C10: Another time base: the lower Precedence is ignored, the higher
          one is taken over, and the position continues
   1.5  B: Prec. 5, base +100
     2  B: T1 Prec. 5, decided 102, run 1, (102, 0, 1)
   3.5  C: Prec. 4, base +500
        = joined, Prec. 5, base +100
   4.5  C: Prec. 9, base +50
        = joined, Prec. 9, base +50
        = T1 decided 52, run 1, (52, 0, 1)
        = T1 at 2.5
~~~

~~~
C11: Three time bases meet one after the other (Section 5.6)
 1.5 to 3.5, every 1 s:
        B: Prec. 3, base +100
     4  B: T1 Prec. 3, decided 104, run 1, (104, 0, 1)
   5.5  C: Prec. 7, base +130
        = T1 at 1.5
   7.5  B: Prec. 9, base +100
        = joined, Prec. 9, base +100
        = T1 decided 104, run 1, (104, 0, 1)
        = T1 at 3.5
~~~

~~~
C12: B starts anew and joins another time base; its Offset is the
          same as before by chance
 1.5 to 3.5, every 1 s:
        B: Prec. 5, base +100
     4  B: T1 Prec. 5, decided 104, run 1, (104, 0, 1)
   5.5  B: Prec. 9, base +40, new Boot Number, same Offset
        = joined, Prec. 9, base +40
        = T1 at 1.5
~~~

~~~
C13: What A sends: a record of each device heard within 20 seconds
   1.5  B: Prec. 5, base +100
     2  C: Prec. 5, base +100, no record, Sequence Number 40
        = sends ANNOUNCE 1 to 2 times within 1.06, Prec. 5, base
          +100, records: B 1 at 1.5, C 40 at 2
    24  = sends ANNOUNCE 1 to 2 times within 1.06, Prec. 5, base
          +100, records: none
~~~
<!-- end -->

## Timelines {#tests-timelines}

<!-- tests:tl -->
~~~
T1: A new state is used and passed on twice; the same state again
          causes nothing
   1.5  B: Prec. 5, base +100
     2  B: T1 Prec. 5, decided 102, run 1, (102, 0, 1), next (104,
          10, 0.5)
        = T1 decided 102, run 1, (102, 0, 1), next (104, 10, 0.5)
        = sends T1 2 to 3 times within 0.25
     3  B: T1 Prec. 5, decided 102, run 1, (102, 0, 1), next (104,
          10, 0.5)
        = T1 at 1
        = sends T1 0 to 1 times within 0.35
     6  = T1 at 11
~~~

~~~
T2: The order of states
   1.5  B: Prec. 5, base +100
     2  B: T1 Prec. 5, decided 102, run 3, (102, 0, 1)
   2.1  C: T1 Prec. 5, decided 101.9, run 9, (102, 1, 1)
        = T1 decided 102, run 3, (102, 0, 1)
   2.2  C: T1 Prec. 5, decided 102, run 1, (102, 2, 1)
        = T1 decided 102, run 1, (102, 2, 1)
   2.3  B: T1 Prec. 5, decided 102, run 9, (102, 3, 1)
        = T1 decided 102, run 1, (102, 2, 1)
   2.4  C: T1 Prec. 5, decided 102, run 2, (102, -4, 1)
        = T1 decided 102, run 2, (102, -4, 1)
   2.5  C: T1 Prec. 5, decided 102, run 2, (102, -5, 1)
        = T1 decided 102, run 2, (102, -4, 1)
   2.6  C: T1 Prec. 5, decided 102, run 2, (102, -4, -1)
        = T1 decided 102, run 2, (102, -4, 1)
   2.7  C: T1 Prec. 5, decided 102, run 2, (102, -4, 1), next (103,
          0, 0)
        = T1 decided 102, run 2, (102, -4, 1), next (103, 0, 0)
   2.8  C: T1 Prec. 5, decided 102.001, run 0, (102, 0, -1)
        = T1 decided 102.001, run 0, (102, 0, -1)
~~~

~~~
T3: Negative times
   1.5  B: Prec. 5, base -5000
     2  B: T1 Prec. 5, decided -4998, run 1, (-4998, 0, 1)
        = T1 decided -4998, run 1, (-4998, 0, 1)
   2.5  B: T1 Prec. 5, decided -4999, run 2, (-4999, 7, 1)
        = T1 at 0.5
~~~

~~~
T4: Not used: another Precedence, Send Time 5 ms ahead and 1.1 s
          behind, Decision Time 6 s ahead, the value 0
   1.5  B: Prec. 5, base +100
     2  B: T1 Prec. 6, decided 101, run 1, (101, 0, 1)
   2.1  B: T1 Prec. 5, decided 101, run 1, (101, 0, 1), Send Time
          102.105
   2.2  B: T1 Prec. 5, decided 101, run 1, (101, 0, 1), Send Time
          101.1
   2.3  B: T1 Prec. 5, decided 108.3, run 1, (101, 0, 1)
   2.4  B: T1 Prec. 5, decided 0, run 1, (101, 0, 1)
        = T1 none
   2.5  B: T1 Prec. 5, decided 101, run 1, (101, 0, 1), Send Time
          102.502
        = T1 decided 101, run 1, (101, 0, 1)
   2.6  B: T1 Prec. 5, decided 107, run 2, (101, 5, 1), Send Time
          101.7
        = T1 decided 107, run 2, (101, 5, 1)
~~~

~~~
T5: A changes a timeline twice, and sends each state three times
   1.5  B: Prec. 5, base +100
     2  do change T1 in 0.5 to (7, 1), new run
        = T1 decided 102, run 1, (102, 0, 0), next (102.5, 7, 1)
        = sends T1 3 to 4 times within 0.1
     3  = T1 at 7.5
        do change T1 in 0.2 to (0, 0), same run
        = T1 decided 103, run 1, (102.5, 7, 1), next (103.2, 0, 0)
        = sends T1 3 to 4 times within 0.1
     4  do change T1 in 0 to (1, 1), new run
        = T1 decided 104, run 2, (103.2, 0, 0), next (104, 1, 1)
~~~

~~~
T6: The state to be changed has a later Decision Time
   1.5  B: Prec. 5, base +100
     2  B: T1 Prec. 5, decided 105, run 4, (102, 0, 1)
   2.1  do change T1 in 0.5 to (7, 1), new run
        = T1 decided 105.000001 by A, run 5, (102, 0, 1), next
          (102.6, 7, 1)
~~~

~~~
T7: An older state is heard: A sends its own, unless it has just done
          so
   1.5  B: Prec. 5, base +100
     2  B: T1 Prec. 5, decided 102, run 2, (102, 0, 1)
   3.2  = sends T1 1 to 3 times within 0.41
   3.5  B: T1 Prec. 5, decided 101, run 1, (101, 0, 1)
        = T1 decided 102, run 2, (102, 0, 1)
   4.2  = sends T1 1 to 3 times within 0.41
   4.5  B: T1 Prec. 5, decided 101, run 1, (101, 0, 1)
~~~

~~~
T8: A timeline that A does not follow: kept and passed on with an
          age, but not with a received age above 600
   1.5  B: Prec. 5, base +100
     2  B: T7 Prec. 5, decided 102, run 1, (102, 0, 1), age 0
        = sends T7 2 to 3 times within 0.25, with age 1
   2.5  B: T8 Prec. 5, decided 102, run 1, (102, 0, 1), age 601
        = T8 none
   2.6  B: T2 Prec. 5, decided 102, run 1, (102, 0, 1), age 700
        = T2 decided 102, run 1, (102, 0, 1)
~~~

~~~
T9: The smaller age counts; the timeline is discarded after 600 s
   1.5  B: Prec. 5, base +100
     2  B: T7 Prec. 5, decided 102, run 1, (102, 0, 1), age 590
     3  B: T7 Prec. 5, decided 102, run 1, (102, 0, 1), age 300
    13  B: Prec. 5, base +100
   100  B: Prec. 5, base +100
   301  B: Prec. 5, base +100
        = T7 decided 102, run 1, (102, 0, 1)
   306  B: Prec. 5, base +100
        = T7 none
~~~

~~~
T10: Two links: A passes the state on twice on the first link and
          three times on the second
     0  do start with two links
   1.5  B: Prec. 5, base +100
     2  B: T1 Prec. 5, decided 102, run 1, (102, 0, 1)
        = sends T1 2 to 3 times within 0.25
        = sends T1 3 to 4 times within 0.1 on the second link
~~~
<!-- end -->

## Checklist {#tests-list}

| To check | Section | Test |
|---|---|---|
| The example messages are produced and read correctly | {{examples}} | compare the octets |
| Messages that have to be discarded change nothing | {{header}} | C4, T4; also change single octets of the common header |
| The Boot Number changes at each start and differs between links; the Sequence Number starts at 1 | {{announce}} | record the messages of several starts |
| ANNOUNCE messages are sent every 0.95 to 1.05 seconds, and none as a response | {{sending}} | record the messages for a minute, with other devices sending |
| The contents of the ANNOUNCE messages that are sent | {{announce}} | C13 |
| Joining, and creating a time base | {{join}} | C1 to C3 |
| A measurement is used only if it is valid | {{measure}} | C4, C5 |
| The limit grows, and old Sequence Numbers are accepted again | {{measure}} | C5, C6 |
| Small corrections are limited | {{small}} | C7 |
| Large errors do not move a device that is not at fault | {{step}} | C8, C9 |
| A device whose own time base has moved returns without changing its timelines | {{step}} | change the time base of A by some seconds with a debugger or a test function while it is aligned with others |
| The time base with the higher Precedence is kept, and positions continue | {{merge}} | C10 to C12 |
| The order of states | {{order}} | T2 |
| Times can be negative | {{format}} | T3 |
| Changing a timeline | {{change}} | T5, T6 |
| Passing on, and answering an older state | {{relay}} | T1, T7, T10 |
| Follower Age | {{forget}} | T8, T9 |
| Recovery from any state of the memory | {{recovery}} | fill parts of the memory of one device with random values in a simulation, and check that all devices agree again |
{: #tab-tests title="Checklist"}

# Open Issues {#open}
{:removeInRFC="true"}

* The UDP port number.  IPv6 has been tested only within one computer.
* The identifier 0x7D in {{over-midi}}.  It is meant for non-commercial use and has to be replaced before the
  protocol is used in products.
* The values of {{constants}}, in particular with many devices.
* The cost of additional copies over UDP with many devices.
* When all devices start at the same time, several time bases are created
  first and then come together.  With an earlier version and 20 devices this took 7
  to 15 seconds.
* If one device has a much longer delay than all others, it can take
  more than a minute until it is aligned.
* A device whose time base has just gone wrong can, until it returns, create a state that is
  off by the same amount.  All devices agree on it until the next
  change.

# Change Log
{:removeInRFC="true"}

0.0.1 (2026-12-29):
: first draft.  Not submitted.

0.0.2 (2026-12-29):
: new message format.  Removed the Clock Number, the
  Stage, and the Hops.
  Passing on no longer depends on what others have sent.  Regular
  TIMELINE messages are sent at a fixed rate per device.  Corrected and
  extended the comparison with existing work.

0.0.3 (2026-12-29):
: stated that accuracy is also a goal.

0.0.4 (2026-12-29):
: new message format.  Added the Precedence.  Which clock is ahead no
  longer matters.  A device whose own clock has moved returns to the others, and the
  others do not follow it.

0.0.5 (2026-12-29):
: Send Time includes the usual delay of the sender.

0.0.6 (2026-12-29):
: the delay added to Send Time is a fixed value.

0.0.7 (2026-12-29):
: multicast addresses, IPv6, and rules for the UDP port.

0.0.8 (2026-12-30):
: rewrote the introduction around different kinds of networks; added the scope.

0.0.9 (2026-12-30):
: clarified the scope for serial lines and synchronous buses.
  Defined the use over lines between two devices and over connectionless radio.

0.0.10 (2026-12-30):
: what was called "shared clock" is now called "shared time base", and the text says that it is
  not the time of day.  The messages are unchanged.

0.0.11 (2026-12-30):
: defined the use over MIDI connections between two devices.  The messages are unchanged.

0.0.12 (2026-12-30):
: added bridges to systems that do not use ta-lslt: how timelines follow MIDI Time Code, MIDI Clock, and NTP servers, relays, a MIDI message for the delay of a source,
  and the use of MIDI Time Code and Open Sound Control for sinks.  The ta-lslt messages are unchanged.

0.0.13 (2026-12-30):
: clarified the text after a review.  The learning of the oscillator's rate is given as a formula, the
  replacement of remembered devices as ordered rules, and the changes by a converter as numbered cases.  Clarified how a converter
  counts MIDI Clock while the source is stopped and after an interruption, and which timelines are converted to Open Sound Control.  Corrected the description of a test setup.  An
  application for a UDP port is described as being considered.  The messages are unchanged.

0.0.14 (2026-12-30):
: the Organization is now the Company ID EA:2D:31 instead of the provisional 32:22:E5, so
  messages do not interoperate with 0.0.13 and earlier.  Nothing else changes.

0.0.15 (2026-12-31):
: moved the connection to systems that do not use ta-lslt to a separate document.  {{bridges}} now only
  states what such a bridge is to the group.  The messages are unchanged.
  Corrected the System Exclusive message in {{examples}}, which still had the old Organization.  Stated the sign of the difference when a time base is taken over,
  and that the regular interval applies to each link.  Added figures that show the order of messages.

0.0.16 (2027-01-01, draft-01):
: a device that takes over another time base and moves its timelines now has to forget with which devices it was
  aligned ({{merge}}).  Without this rule, all devices could agree on wrong positions when three time bases met one after the other.  Added tests of an
  implementation, a figure, and an example of a frame on a serial line.  Clarified: times are signed; the encoding and length of the Group Name; values that must not be 0; which
  Sequence Numbers count as heard; the limit of the total; that large errors are counted over all devices; the meaning of acting as if just started;
  how states are passed on; and the Follower Age.  The messages are unchanged, and devices with this version and 0.0.15 can work together.

# Acknowledgments
{:numbered="false"}

This protocol was designed and implemented with the help of an AI
coding assistant.
