---
title: "ta-lslt: Loosely Synchronized Leaderless Timelines"
abbrev: "ta-lslt"
category: exp
docname: draft-kodama-talslt-00
submissiontype: independent
ipr: trust200902
v: 3
date: 2026-12-30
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
    date: 2026-12
    target: https://tadfmac.github.io/ta-link-spec-draft/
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
  IEEE802c:
    title: "IEEE Standard for Local and Metropolitan Area Networks: Overview and Architecture--Amendment 2: Local Medium Access Control (MAC) Address Usage"
    author:
      org: IEEE
    date: 2017
    seriesinfo:
      IEEE Std: 802c-2017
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
  OSC:
    title: "The Open Sound Control 1.0 Specification"
    author:
      - name: Matt Wright
    date: 2002-03
    target: https://opensoundcontrol.stanford.edu/spec-1_0.html
  MIDI:
    title: "MIDI 1.0 Detailed Specification"
    author:
      org: MIDI Association
    date: 1996
    target: https://midi.org/midi-1-0-detailed-specification
  ESPNOW:
    title: "ESP-NOW"
    author:
      org: Espressif Systems
    target: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/network/esp_now.html
  COBS:
    title: "Consistent Overhead Byte Stuffing"
    author:
      - name: S. Cheshire
      - name: M. Baker
    date: 1999
    seriesinfo:
      "IEEE/ACM": "Transactions on Networking, vol. 7, no. 2, pp. 159-172"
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
agree on where in the performance they are.  Within one kind of network there are good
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
* agreeing on the current position of each timeline, and
* agreeing on a change that will happen at a stated time.

What a position means, and what a device does when a position is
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
  Ethernet and Wi-Fi.  It requires support for it in every bridge on the way, and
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

Timeline:
: A position that depends on the shared time base, identified by a Timeline
  Number.

Segment:
: A start time, the position at that time, and a rate.

Following:
: A device follows a timeline when its application has asked for it.

Source, sink:
: A system that does not use ta-lslt and that a timeline follows (source), or that follows a timeline (sink).

Bridge:
: A device that connects its group with another link or with another system ({{bridges}}).

Converter:
: The function of a bridge that exchanges the position of a timeline with a system that does not use ta-lslt.

Relay:
: A device or program between a source and a bridge that passes the messages of the source on, but is not a device of the group ({{source-relay}}).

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
use two's complement.  Times are in microseconds.  One lower-layer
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
| 8 | 16 | Group Name, padded with zero octets |
{: #tab-header title="Common header"}

Organization is 32:22:E5 (provisional), a value from the
Administratively Assigned Identifier quadrant of the local address space
of {{IEEE802c}}.  It is not registered.  It will be replaced if a
Company ID is obtained; until then it is for experiments only and MUST
NOT be used in products.  The first four octets are the same over every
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
own, or if the message is too short for its contents.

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
| 60 | 8 | Offset (signed): shared time base minus local clock of the sender |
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
start or once; it is not an address.  It MUST NOT be 0.  The Boot
Number MUST change at each restart of the device and MUST differ between its links.
The Sequence Number starts at 1 and increases by one with each ANNOUNCE
message on the link.

## TIMELINE {#timeline-msg}

| Offset | Size | Field |
|---|---|---|
| 24 | 8 | Precedence of the shared time base |
| 32 | 8 | Send Time: shared time base |
| 40 | 4 | Timeline Number, not 0 |
| 44 | 4 | Run |
| 48 | 8 | Decision Time: shared time base, not 0 |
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
| 0 | 8 | Start Time: shared time base |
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
octets.  There is no default name: a device whose name is not
configured sends nothing and accepts nothing, unless a person has asked it to take a name as described below.  Two groups can therefore
operate in the same place without affecting each other, except that
they share the capacity of the lower layer.

To add a device without typing the name, a person can make a member
send messages with INVITE set and make the new device listen.  The new
device takes the name from messages with INVITE set.  If it sees two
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

A device that restarts does the same and does not need to remember
anything.

A shared time base of 10^18 or more in magnitude, or a Precedence above
2^64 - 2^40, is impossible.  A device that finds itself with such a value MUST act as if it had
just started, and a device MUST ignore ANNOUNCE messages with such
values.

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

A MUST ignore the record unless its Boot Number and Sequence Number
match a message that A sent on this link since its last start and
within the last 20 seconds.  A MUST ignore an ANNOUNCE message with the
same Boot Number and a Sequence Number that is not newer than the last
one from that device, unless nothing was heard from that device for 3
seconds.

A MUST ignore a measurement whose total is negative or is not below the
limit for that device.  The limit:

* starts at 20 ms, or at twice the usual limit of the link if that is
  smaller;
* is doubled if no measurement was accepted from that device for 10
  seconds although records arrived; and
* is multiplied by 0.9 after each accepted measurement whose total is below half
  of the limit, but does not become smaller than 2 ms.

The usual limit of a link is a moving average, over the accepted measurements of
that link, of twice the total; how it is averaged is a local choice.

The limit has to be able to grow, because a fixed limit would keep
devices apart forever on a slow link.

## Small Corrections {#small}

When A and B have the same Precedence and the error is small ({{step}}), A moves its shared time base towards that of B by

~~~
correction = error / 4 * weight            0.25 <= weight <= 1
~~~

and changes its shared time base by no more than 1 ms per second in total.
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
Precedence and a small error, and what their Offset was at that time.  Room for 64 devices is
RECOMMENDED.  If A finds a large error with B at the same Precedence:

* If A remembers B, and the Offset of B has changed by less than half of
  the error since then, B has not moved, so A has.  A sets its shared
  time base to that of B.  It keeps its timelines as they are, because
  their times were given on the time base to which it returns.
* Otherwise A does nothing and leaves the correction to B.
* If A has seen large errors at the same Precedence for more than 5
  seconds, without a pause of more than 3 seconds, the case is not going to be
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

When A takes over another time base that differs from its own by d, it MUST add d to
all times in the timelines it holds, Decision Time and Start Times, so that
the positions continue unchanged.  The only exception is that A
remembers B and finds, as in {{step}}, that A itself has moved; then it
MUST NOT add d.

## Remembering Other Devices {#peers}

A device can limit the number of devices it remembers; at least 8 are
RECOMMENDED.  Two devices can only measure each other while each
remembers the other, so entries need to stay long enough.

If a device that is not remembered is heard and there is no room, the first of these rules that applies to an entry
decides whether it can be replaced:

1. If nothing was heard from its device for 5 seconds, it can be replaced.
2. If its limit ({{measure}}) is being raised and it has been kept for less than 60 seconds, it cannot be replaced.
3. If it has no recent measurement, and at least one of the following is true, it can be replaced after it has been kept for 3 seconds:
   the new device or this device has not joined, their Precedence differs, or the new device has sent a record of this device.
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

* The current segment is the segment in effect now, or, if the device
  has no state, a segment that starts now at position 0 with Rate 0.
* The next segment describes the change.  Its Start Time SHOULD be far enough
  in the future for the message to reach all devices; the application
  chooses it.
* The Decision Time is the present shared time, or, if the state being
  replaced has a Decision Time that is not earlier, that value plus one.
* The Decider is the Device Number.
* Run increases by one if the timeline starts anew, and stays the same
  if a running timeline is adjusted.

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

After receiving a newer state:
: The device sends it on twice: at a random time 5 to 50 ms after receipt,
  and again 60 to 150 ms later.  On its other links it sends the state
  three times, 30 ms apart.  A still newer state replaces what has not been
  sent yet.

After hearing an older state:
: The device sends its own state once after a random time of 3 to 100
  ms, unless it has sent it within the last 300 ms or is about to.

At other times:
: The device sends one of the states it holds every 0.4 to 0.6 seconds.
  It chooses at random, and prefers those that it has not sent for
  long.  The choice of one device is independent of that of others.

What a device sends does not depend on how often it has heard the same
state from others.  The random times keep devices from sending together, as in
{{RFC5148}}.  The regular traffic of a device is about two messages per second,
however many timelines there are.

## Forgetting {#forget}

Follower Age tells how long ago a device that follows the timeline was
heard.  A follower sends 0.  A device that keeps the timeline sends the time
since the last evidence of a follower, rounded up to the next
second, at most 65535.  A receiver takes the smaller of its own age and
the received one.

A device MUST discard a timeline that it does not follow when its age
exceeds 600 seconds, and MUST NOT start to keep one whose received
Follower Age exceeds 600.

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

How a timeline is connected to systems that do not use ta-lslt is described in {{bridges}}.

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
frame.  The line can therefore also carry other data, such as text, as long as it contains no zero octet.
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
second, and so on.  Bits without a member, and bit 7, are 0.

A receiver ignores System Exclusive messages that do not begin in this way, and those with a wrong
CRC.  The connection can also carry any other MIDI messages.  System Real-Time messages can appear
within a System Exclusive message and do not end it.
The Receive Time is the arrival of the first octet.  If the
operating system states the time of arrival, a device uses that time.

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

A bridge is a device that connects its group with something that the other devices cannot reach directly.  There are two
kinds, and one device can be both:

Between links:
: A device with two or more links.  Everything it has to do is described in the sections above:
  it measures and corrects on every link ({{measure}}), and it passes timelines from one link to the others
  ({{relay}}).  It needs no configuration and no further rules.

To another system:
: A device that exchanges the position of timelines with a device or program that does not use ta-lslt.
  The function that does this is called a converter.  It is the subject of this section.

A converter has one of two directions.  With a source, for example a device that sends MIDI Clock, a
timeline follows the other system ({{source}}).  With a sink, for example a program that shows the position, the other
system follows a timeline ({{sink}}).

A converter uses only the interface of {{interface}}.  It changes timelines with TIMELINE messages as any other device does, and needs no
message of its own within the group.  Other devices do not need to know that
there is a source, and no message says so.  A converter MUST NOT adjust the shared time base to a source.

The timeline that a converter uses is configured.  Two sources MUST NOT be configured for the same timeline, except for several bridges
that receive the same source.

## Following a Source {#source}

A converter for a source turns what arrives into observations.  An observation is a local time t and
the position p of the source at that time; t is the time at which the first octet of the message arrived.  {{source-mtc}}, {{source-clock}}, and {{source-ntp}} state how they are obtained.  The rest is the
same for all sources.

### Delay of the Source {#source-delay}

Within the group, the delay is measured in both directions and removed.  Most sources only send, so the delay from the source to the
bridge cannot be measured.  It remains as an error unless it is known.  Therefore:

* The device closest to the source SHOULD be the bridge.  A relay ({{source-relay}}) adds a delay that
  nobody can measure; if it becomes the bridge itself, this delay is inside the group.
* A converter SHOULD have a setting for the delay D of the source, 0 by default.  An observation made at the local time
  t is used as if it had been made at t - D.  D is a fixed value for the kind of source and connection.  It is not
  adjusted in operation by the converter.  A source can state it ({{delay-message}}).

D is applied before the timeline is changed.  Positions in TIMELINE messages are
already corrected, and other devices MUST NOT correct for the delay again.

### Relays Between the Source and the Bridge {#source-relay}

A source cannot always be connected to the bridge directly.  For example, two USB devices need a computer between them.  If this computer
passes the messages on without joining the group, it is a relay:

~~~
source --> relay --> bridge <==> other devices of the group
     one direction           both directions, delay measured
~~~

A relay is part of the way from the source to the bridge.  What tells it from a bridge is that it has no shared time base.

* It passes the messages of the source on at once, unchanged, and in the same order.
* Its delay is part of D.  If the source tells a delay ({{delay-message}}), a relay that knows the delay of its own part of the way SHOULD add it to the
  value before it passes the message on.  This is the only message that a relay changes.
* Most existing devices cannot tell a delay.  A relay for which the delay is configured SHOULD then send the message
  in place of the source, with the delay from the source to the bridge.  If the source tells a delay itself, the relay only adds its own part.

If the computer can join the group, it SHOULD be the bridge instead of a relay.

### Changing the Timeline

The converter puts a straight line through the observations of the last seconds, for example by the method of least squares; the method is a local choice.  The line gives the
speed v of the source, in units of the position per microsecond, and the expected position at any time.  Until the observations cover the shortest time in
{{tab-source-constants}}, the line has the usual speed of the source, which is given for each kind of source below, and goes through the
mean point of the observations.

Observations SHOULD be thinned out to one per 100 ms: the one that arrived with the least delay, that is, with the greatest value of p - v * t.

An observation that differs from the line through the earlier ones by more than the limit J is not used.  If this happens three times in a
row, the source has jumped or changed its speed: all earlier observations are discarded, and the line begins anew with the third one.

To change the timeline, the converter chooses a Start Time Ts which is the lead time L after the present.  Let

* P be the position of the source expected at Ts, and
* X be the position of the timeline at Ts according to its present state.

It creates a new state as in {{change}}, whose next segment has the Start Time Ts and:

| | Case | Position | Rate | Run |
|---|---|---|---|---|
| 1 | The source starts, or the timeline has no state or another Unit | P | 65536 * v | + 1 |
| 2 | The source runs, but the timeline is stopped | P | 65536 * v | + 1 |
| 3 | The magnitude of (P - X) / v is more than J | P | 65536 * v | same |
| 4 | Otherwise | X | 65536 * (v + (P - X) / Tc) | same |
| 5 | The source stops at, or is moved while stopped to, position p | p | 0 | same |
{: #tab-source title="Next segment for a source"}

Case 5 is used when the source stops or is moved while stopped.  Otherwise the first of the cases 1 to 4 that applies is used.  If there is no state, Run becomes 1 in every case.
When the source stops, the timeline goes on until Ts and then returns to p.  An application that knows the next segment can stop its output earlier, at p.

In case 4 the position does not jump; the difference disappears over the time Tc, which is the time until the next planned
change, but at least 1 second.  Case 4 is not used while a next segment is waiting to take effect, because the change would replace it
({{change}}) and the timeline would not be at X.  The Rate SHOULD NOT differ from that of the source by more than 5 percent.
If the local clock and the shared time base run at different speeds, v is converted to the shared time base.

When the source starts, all earlier observations are discarded.  Cases 1, 2, 3, and 5 are handled at once, but after a change, case 1, 2, or 3 is used again only 0.25 seconds later.  A start of the source does not wait for this.  X takes a next
segment into account that is waiting to take effect.  For case 4, the converter makes one change per interval T, even if there is no difference, so that other
bridges can see that it is working.  After a start or a jump, the first intervals are shorter: 0.25, 0.5, 1, 2, and 4 seconds, and
then T.  While the source is stopped, no changes are made.

| Name | Value |
|---|---|
| Lead time L | 200 ms |
| Interval T | 5 s |
| Limit J | 20 ms; 10 ms for MIDI Clock; 50 ms for NTP |
| Time used for the line | 10 s; 4 s for MIDI Clock; the last 16 answers for NTP |
| Shortest time for the speed | 3 s; 1 s for MIDI Clock; 3 answers for NTP |
{: #tab-source-constants title="Values for converters"}

The source has priority: if another device stops or moves the timeline, the converter puts it back with its next
change.

### Loss of the Source, and Several Bridges

If nothing arrives from the source any more, the converter makes no changes.  The timeline then goes on at its last Rate.
A source whose messages simply end when it stops needs a time after which the converter stops
the timeline ({{source-mtc}}).

Several bridges can receive the same source.  They do not need to know each other.  A converter makes no change of case 4 in {{tab-source}} while the
present state was decided by another device less than 10 seconds ago.  If that device fails, this one continues.

## MIDI Time Code as a Source {#source-mtc}

The timeline has Unit 1, and its position is the time code since 00:00:00:00.  The usual speed v is 1.

Let N be the number of frames since 00:00:00:00 for the hours h, minutes m, seconds s, and frames f, with 24, 25, or 30 frames counted
per second (R):

~~~
N = ((h * 60 + m) * 60 + s) * R + f
~~~

For the drop-frame type, R is 30, and 2 * (M - floor(M / 10)) with M = h * 60 + m is subtracted from N.  The position in
microseconds is N * 1000000 / F, where F is the number of frames per second:

| Type | R | F |
|---|---|---|
| 0 | 24 | 24 |
| 1 | 25 | 25 |
| 2 (drop-frame) | 30 | 30000 / 1001 |
| 3 | 30 | 30 |
{: #tab-mtc title="Types of MIDI Time Code"}

Time code begins again after 24 hours.  The position then jumps back to 0.

Quarter Frame (F1 and one octet):
: Bits 4 to 6 of the octet are the piece number, bits 0 to 3 a part of the time code.  Pieces 0 and 1 are the low and high four bits of f, 2 and 3 of s, 4 and 5 of m,
  and 6 and 7 of the hours octet.  Bits 0 to 4 of the hours octet are h, bits 5 and 6 the type.  Eight messages with the piece numbers 0 to 7 give one time code, which was valid when piece 0 was sent.  When piece 7
  arrives after pieces 0 to 6 in order, the position is that of the frame number N + 7/4.  From then on, every message that continues the order
  is an observation, one quarter of a frame after the one before.  After a gap in the order, the converter waits for the next complete time code.

Full Message (F0 7F, any device ID, 01 01, h, m, s, f, F7):
: The source has stopped at, or was moved to, this position.  The hours octet contains the type, as in Quarter Frame
  messages.

If there is no observation for 2 seconds, the converter stops the timeline at the position of the last one.  Time
code that runs backwards gives no observations, because its pieces are not in this order; the timeline therefore stops.

## MIDI Clock as a Source {#source-clock}

The timeline has Unit 2.  The converter counts the Timing Clock messages (F8) with a number n.  The
position is n * 1000000 / 24.  The usual speed is computed from the last 24 intervals between Timing Clock messages, or as many as there are, but at least 6.  If the average of the last 6 differs from it
by more than 2 percent, that average is used instead.  Messages that arrive while the source is stopped are used for this speed, too.  Intervals of more than 250 ms do not count, and earlier ones are
forgotten after them.  Before 6 intervals are known, there are no observations, but n is counted.  At 120 quarter notes per
minute, the Rate is 131072.

| Message | Effect |
|---|---|
| Start (FA) | n = 0 for the next Timing Clock; the source starts |
| Timing Clock (F8) | if the source runs, an observation with the number n, after which n increases by 1; if it is stopped, n does not change |
| Stop (FC) | the source stops at the position for n |
| Continue (FB) | the source starts; the next Timing Clock has the number n |
| Song Position Pointer (F2) with the value b | n = 6 * b; if the source is stopped, the timeline moves there, if it runs, the line begins anew |
{: #tab-clock title="MIDI Clock"}

A converter that has not yet received Start or Song Position Pointer does not know the position.  It does not change the timeline until it
does.

If the source runs and more than 250 ms have passed since the last Timing Clock, the connection is taken as interrupted.  Because of this limit,
tempos below 10 quarter notes per minute are not supported.  The first Timing Clock after Start or
Continue is not checked, because some devices send none while they are stopped.

After an interruption, the converter sets n to the number that is closest to the position expected from the line through the observations before it, but
not to a lower one.  If there was no line yet, n cannot be corrected.  A shorter loss cannot be told from a change of the tempo and is not corrected: the timeline is
behind by the lost messages, and further behind with each loss, until the next Start or Song Position Pointer.

If no messages arrive at all, the timeline goes on, because this source tells when it stops.

## An NTP Server as a Source {#source-ntp}

The timeline has Unit 1.  Its position is the time of day in microseconds since 1970-01-01 00:00 UTC, without leap seconds, minus an origin that
is configured and is 0 by default.  The usual speed is 1.  The converter is a client as in {{RFC5905}} that does not set any clock.

With the local times t1 of the request and t4 of the answer, and the server's Receive Timestamp T2 and Transmit
Timestamp T3, the observation is

~~~
t = t4        p = T3 + ((t4 - t1) - (T3 - T2)) / 2 - origin
~~~

NTP measures in both directions, so D is 0.  The converter SHOULD prefer answers with a short delay.  It asks a few times
at intervals of 2 seconds at first, and then not more often than once in 64 seconds, unless the server
is operated for this purpose.  It obeys the messages by which a server limits its use.  An answer from a server that is
not synchronized is not used.

The shared time base does not become the time of day by this; only the position of this timeline does.

## Telling the Delay of a Source {#delay-message}

A bridge often has no screen, while the source knows its own delay or can be told it.  A
source that is connected by MIDI can send the following System Exclusive message to the bridge:

| Octets | Meaning |
|---|---|
| F0 7D 6C 63 | System Exclusive, identifier as in {{over-midi}}, "lc" for converters |
| 01 | Delay of the source |
| d0 d1 d2 | D in microseconds = d0 + 128 * d1 + 16384 * d2, each 0 to 127 |
| F7 | end |
{: #tab-delay title="Delay of a source"}

For example, F0 7D 6C 63 01 7E 08 00 F7 tells a delay of 1150 microseconds.

"When a message of mine reaches you, it states the position that I had D ago."  The value covers everything between the position in the source and the arrival
at the next receiver; relays on the way add their part ({{source-relay}}).  It applies to the MIDI Time Code and MIDI Clock that arrive by the same connection, and
replaces the configured value until the bridge restarts.  The source, or the relay in its place, SHOULD send it when it is connected and before
each start.  It is a fixed value and SHOULD NOT be changed while the source runs.

This message is between the source, relays, and the bridge only.  It is not a ta-lslt message, and a bridge MUST NOT pass it on to the
group.  A bridge ignores messages that begin with F0 7D 6C 63 and continue in another way.

## Following a Timeline: Sinks {#sink}

A converter for a sink reads the timeline and tells the other system.  If it is known how long the other system takes until its
output is seen or heard, the converter tells everything ahead of time by this latency: it uses the position at the present time plus the
latency.  Like D, the latency is a fixed value.

A pending next segment is known before it takes effect.  Where the other system can use this, the converter SHOULD announce it, because a system
that is told only at the moment of the change is always late.

MIDI Time Code:
: Only for Unit 1.  While the Rate is positive, the converter sends the Quarter Frame messages, each at the time at which the position reaches
  it, beginning with piece 0 of a time code with an even frame number.  When the timeline starts, stops, or jumps, it sends one
  Full Message.  Before position 0, nothing is sent.

Open Sound Control {{OSC}}:
: The addresses in {{tab-osc}}, where n is the Timeline Number.  Times and positions are in seconds, and all
  numbers are floating-point numbers (f) except where i is given.

For Open Sound Control, only timelines with Unit 1 are converted.  A rate of 1 is normal speed, that is, the Rate field divided by 65536.

| Address | Arguments | Meaning |
|---|---|---|
| /lslt/n/position | f | position, many times per second |
| /lslt/n/state | i f i | running (1 or 0), rate, Run; after a change, and once per second |
| /lslt/n/next | f f f | an agreed change: time until then, position and rate from then on |
| /lslt/n/start, /stop, /continue | none | to the converter: change the timeline |
| /lslt/n/locate | f | to the converter: go to this position |
| /lslt/latency | f | to the converter: the latency of the program |
{: #tab-osc title="Open Sound Control"}

An argument of 0 with start, stop, or continue, as sent when a button is released, is ignored.

Other systems can be connected in the same way.  This document does not describe how MIDI Clock is produced from a timeline.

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
| Regular interval of TIMELINE, per device | 0.4 to 0.6 s |
| Acceptance of Send Time | 3 ms ahead to 1 s behind |
| Acceptance of Decision Time | up to 5 s ahead |
| Forgetting | 600 s |
{: #tab-constants title="Constants"}

# Implementation Status {#status}
{:removeInRFC="true"}

This section follows {{RFC7942}}.  There is one experimental
implementation by the author, a C core used unchanged in a
simulation, on microcontrollers over ta-link, and on two operating
systems over UDP.  It is not published yet.  It can additionally use an option of ANNOUNCE
that this document does not define; the results marked with an asterisk
were obtained with it.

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
* A microcontroller that only sends MIDI Clock over USB as the source ({{source}}), and a wireless microcontroller at the
  other end of the group.  With a computer that only passed the messages on to the bridge, the
  timeline was 1.4 ms late in the median.  With that computer as the bridge it was 0.3 ms late,
  of which about 0.25 ms is the resolution of the display.  In another run with the first arrangement, it was
  1.2 ms late without a value for D, and 0.2 ms late after the source had told a delay of 1.15 ms ({{delay-message}}).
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

A converter ({{bridges}}) extends this to the other system: whoever can send to it, for example by Open Sound Control, can change the timelines
that it serves.  It SHOULD accept messages only from the configured system.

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

These messages use the provisional Organization identifier.

ANNOUNCE with one record, sent one second after its sender created the shared time base (92 octets):

~~~
32 22 e5 02 01 01 00 01  62 65 6e 63 68 2d 30 31
00 00 00 00 00 00 00 00  08 91 19 a2 2a b3 3b 81
00 00 00 00 00 00 00 a1  55 66 77 01 00 00 00 02
01 00 00 00 00 00 00 00  00 4c 4b 40 ff ff ff ff
ff c2 f7 00 00 00 00 00  00 00 00 b2 55 66 77 01
00 00 00 01 00 00 00 00  00 16 e3 60
~~~

TIMELINE with a next segment: timeline 1 starts in 0.5 seconds at position 0 with normal speed (108 octets):

~~~
32 22 e5 02 01 02 02 01  62 65 6e 63 68 2d 30 31
00 00 00 00 00 00 00 00  08 91 19 a2 2a b3 3b 81
00 00 00 00 00 16 e3 60  00 00 00 01 00 00 00 01
00 00 00 00 00 16 e3 60  00 00 00 00 00 00 00 a1
01 00 00 00 00 00 00 00  00 16 e3 60 00 00 00 00
00 00 00 00 00 00 00 00  00 00 00 00 00 1e 84 80
00 00 00 00 00 00 00 00  00 01 00 00
~~~

The same TIMELINE message as a System Exclusive message, as defined in {{over-midi}} (131 octets):

~~~
f0 7d 6c 74 04 32 22 65  02 01 02 02 00 01 62 65
6e 63 68 2d 00 30 31 00  00 00 00 00 50 00 00 00
08 11 19 22 0a 2a 33 3b  01 00 00 00 08 00 00 16
63 60 00 00 00 00 01 00  00 00 01 00 20 00 00 00
00 16 63 60 00 00 00 00  00 00 00 00 01 21 01 00
00 00 00 00 10 00 00 00  16 63 60 00 00 00 00 00
00 00 00 00 00 00 00 00  00 00 00 00 18 00 00 1e
04 00 00 00 00 00 00 00  00 00 00 00 18 01 00 00
14 77 f7
~~~

# Open Issues {#open}
{:removeInRFC="true"}

* The UDP port number.  IPv6 has been tested only within one computer.
* The final Organization identifier.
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

* 0.0.13 (2026-12-30): clarified the text after a review.  The learning of the oscillator's rate is given as a formula, the
  replacement of remembered devices as ordered rules, and the changes by a converter as numbered cases.  Clarified how a converter
  counts MIDI Clock while the source is stopped and after an interruption, and which timelines are converted to Open Sound Control.  Corrected the description of a test setup.  An
  application for a UDP port is described as being considered.  The messages are unchanged.
* 0.0.12 (2026-12-30): added bridges to systems that do not use ta-lslt: how timelines follow MIDI Time Code, MIDI Clock, and NTP servers, relays, a MIDI message for the delay of a source,
  and the use of MIDI Time Code and Open Sound Control for sinks.  The ta-lslt messages are unchanged.
* 0.0.11 (2026-12-30): defined the use over MIDI connections between two devices.  The messages are unchanged.
* 0.0.10 (2026-12-30): what was called "shared clock" is now called "shared time base", and the text says that it is
  not the time of day.  The messages are unchanged.
* 0.0.9 (2026-12-30): clarified the scope for serial lines and synchronous buses.
  Defined the use over lines between two devices and over connectionless radio.
* 0.0.8 (2026-12-30): rewrote the introduction around different kinds of networks; added the scope.
* 0.0.7 (2026-12-29): multicast addresses, IPv6, and rules for the UDP port.
* 0.0.6 (2026-12-29): the delay added to Send Time is a fixed value.
* 0.0.5 (2026-12-29): Send Time includes the usual delay of the sender.
* 0.0.4 (2026-12-29): new message format.  Added the Precedence.  Which clock is ahead no
  longer matters.  A device whose own clock has moved returns to the others, and the
  others do not follow it.
* 0.0.3 (2026-12-29): stated that accuracy is also a goal.
* 0.0.2 (2026-12-29): new message format.  Removed the Clock Number, the
  Stage, and the Hops.
  Passing on no longer depends on what others have sent.  Regular
  TIMELINE messages are sent at a fixed rate per device.  Corrected and
  extended the comparison with existing work.
* 0.0.1 (2026-12-29): first draft.  Not submitted.

# Acknowledgments
{:numbered="false"}

This protocol was designed and implemented with the help of an AI
coding assistant.
