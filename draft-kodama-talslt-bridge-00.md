---
title: "Bridges Between ta-lslt and Other Systems"
abbrev: "ta-lslt Bridges"
category: exp
docname: draft-kodama-talslt-bridge-00
submissiontype: independent
ipr: trust200902
v: 3
date: 2027-01-01
keyword:
  - timeline
  - MIDI
  - time code
  - show control
  - tempo
author:
  -
    fullname: "Hideyuki Kodama"
    organization: "TripArts Music"
    email: "tadfmac@gmail.com"

normative:
  TALSLT:
    title: "ta-lslt: Loosely Synchronized Leaderless Timelines"
    author:
      - name: Hideyuki Kodama
    date: 2026-12-31
    seriesinfo:
      Internet-Draft: draft-kodama-talslt-00
    target: https://datatracker.ietf.org/doc/html/draft-kodama-talslt-00
  RFC5905:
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

informative:
  RFC7942:
  WEBAUDIO:
    title: "Web Audio API"
    author:
      org: W3C
    date: 2021-06-17
    target: https://www.w3.org/TR/2021/REC-webaudio-20210617/

--- abstract

ta-lslt lets a group of nearby devices share a time base and timelines.
This document specifies how a device of such a group connects a timeline to a system that does not
use ta-lslt: how a timeline follows MIDI Time Code, MIDI Clock, an NTP
server, or the clock of a computer or an audio output, and how MIDI Time Code, MIDI Clock, Open Sound Control, and sounds at given positions are
produced from a timeline.  The ta-lslt protocol itself is not changed.

--- middle

# Introduction

ta-lslt {{TALSLT}} defines how the devices of a group share timelines.  It leaves
open how a timeline is connected to other systems.  To the group, a device that makes such a connection is a
device like any other.  In this document, "bridge" always means a bridge of this kind, not one between two links.

This document describes this connection for some common systems: MIDI Time Code and MIDI Clock {{MIDI}}, NTP {{RFC5905}}, the clocks of computers and audio outputs, and Open Sound Control {{OSC}}.  A bridge that connects one of them as described here behaves
predictably, and bridges, sources, and relays of different makers work together.
An implementation can support any part of this document.  Other systems, and other ways to connect the same ones, are possible.  They
only have to meet Section 9 of {{TALSLT}}.

# Conventions and Terminology

## Requirements Language

{::boilerplate bcp14-tagged}

## Terminology

The terms of {{TALSLT}} are used, and in addition:

Source, sink:
: A system that does not use ta-lslt and that a timeline follows (source), or that follows a timeline (sink).

Converter:
: The function of a bridge that exchanges the position of a timeline with a source or a sink.

Relay:
: A device or program between a source and a bridge that passes the messages of the source on, but is not a device of the group ({{source-relay}}).

A converter has one of two directions.  With a source, for example a device that sends MIDI Clock, a
timeline follows the other system ({{source}}).  With a sink, for example a program that shows the elapsed time, the other
system follows a timeline ({{sink}}).  A converter uses only the interface in Section 7 of {{TALSLT}}.
The timeline that it uses is configured.

# Following a Source {#source}

A converter for a source turns what arrives into observations.  An observation is a local time t and
the position p of the source at that time; t is the time at which the first octet of the message arrived.  If the operating system tells this time, it SHOULD be used instead of the
time at which the program reads the message.  {{source-mtc}}, {{source-clock}}, {{source-ntp}}, and {{source-audio}} state how observations are obtained.
Only with an NTP server is the position a time of day; with the other sources it tells how far something has advanced.  The rest is the
same for all sources.

## Delay of the Source {#source-delay}

Within the group, the delay is measured in both directions and removed.  Most sources only send, so the delay from the source to the
bridge cannot be measured.  It remains as an error unless it is known.  Therefore:

* The device closest to the source SHOULD be the bridge.  A relay ({{source-relay}}) adds a delay that
  nobody can measure; if it becomes the bridge itself, this delay is inside the group.
* A converter SHOULD have a setting for the delay D of the source, 0 by default.  An observation made at the local time
  t is used as if it had been made at t - D.  D is a fixed value for the kind of source and connection.  It is not
  adjusted in operation by the converter.  A source can state it ({{delay-message}}).

D is applied before the timeline is changed.  Positions in TIMELINE messages are
already corrected, and other devices MUST NOT correct for the delay again.

## Relays Between the Source and the Bridge {#source-relay}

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
* Most existing devices cannot tell a delay.  A relay for which the delay is configured SHOULD then tell it
  in place of the source, with the delay from the source to the bridge.  If the source tells a delay itself, the relay only adds its own part.

If the computer can join the group, it SHOULD be the bridge instead of a relay.

## Changing the Timeline

The converter puts a straight line through the observations of the last seconds, for example by the method of least squares; the method is a local choice.  The line gives the
speed v of the source, in units of the position per microsecond, and the expected position at any time.  Until the observations cover the shortest time in
{{tab-source-constants}}, the line has the usual speed of the source, which is given for each kind of source below, and goes through the
mean point of the observations.

Observations SHOULD be thinned out to one per 100 ms: the one that arrived with the least delay, that is, with the greatest value of p - v * t.

An observation is not used if its position differs from the line through the earlier ones by more than J * v, where J is the limit in {{tab-source-constants}}.  If this happens three times in a
row, the source has jumped or changed its speed: all earlier observations are discarded, and the line begins anew with the third one.

To change the timeline, the converter chooses a Start Time Ts which is the lead time L after the present.  Let

* P be the position of the source expected at Ts, and
* X be the position of the timeline at Ts according to its present state.

It creates a new state as in Section 6.3 of {{TALSLT}}, whose next segment has the Start Time Ts and:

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
(Section 6.3 of {{TALSLT}}) and the timeline would not be at X.  The Rate SHOULD NOT differ from that of the source by more than 5 percent.
If the local clock and the shared time base run at different speeds, v is converted to the shared time base.

MIDI Clock tells when the source starts ({{source-clock}}).  The others do not: there, the source starts with the first observation that is made while it is not running.
When the source starts, all earlier observations are discarded.  Cases 1, 2, 3, and 5 are handled at once, but after a change, case 1, 2, or 3 is used again only 0.25 seconds later.  A start of the source does not wait for this.  X takes a next
segment into account that is waiting to take effect.  For case 4, the converter makes one change per interval T, even if there is no difference, so that other
bridges can see that it is working.  After a start or a jump, the first intervals are shorter: 0.25, 0.5, 1, 2, and 4 seconds, and
then T.  While the source is stopped, no changes are made.

| Name | Value |
|---|---|
| Lead time L | 200 ms |
| Interval T | 5 s |
| Limit J | 20 ms; 10 ms for MIDI Clock; 50 ms for NTP; 3 ms for the clock of a computer; 6 ms for an audio output |
| Time used for the line | 10 s; 4 s for MIDI Clock; the last 16 answers for NTP |
| Shortest time for the speed | 3 s; 1 s for MIDI Clock; 3 answers for NTP |
{: #tab-source-constants title="Values for converters"}

The source has priority: if another device stops or moves the timeline, the converter puts it back with its next
change.

## Loss of the Source, and Several Bridges

If nothing arrives from the source any more, the converter makes no changes.  The timeline then goes on at its last Rate.
A source whose messages simply end when it stops needs a time after which the converter stops
the timeline ({{source-mtc}}).

Several bridges can receive the same source.  They do not need to know each other.  A converter makes no change of case 4 in {{tab-source}} while the
present state was decided by another device less than 10 seconds ago.  If that device fails, this one continues.

# MIDI Time Code as a Source {#source-mtc}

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

Time code that is used with 23.976 or 29.97 frames per second without dropped frames arrives as type 0 or 3.  The position is then what the time code shows, which
differs from the time that has passed by 0.1 percent, or 3.6 seconds per hour.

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

# MIDI Clock as a Source {#source-clock}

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

~~~
Source                 Converter                  Group
|                      |                          |
|--- F8, F8, ... ----->|  stopped: speed only     |
|--- FA -------------->|                          |
|--- F8 (n = 0) ------>|  first observation       |
|                      |--- TIMELINE, case 1 ---->|  Run + 1
|--- F8 (n = 1) ------>|                          |
|--- F8 (n = 2) ------>|                          |
|       ...            |--- TIMELINE, case 4 ---->|  again and again
|--- FC -------------->|                          |
|                      |--- TIMELINE, case 5 ---->|  Rate 0
|                      |                          |
~~~
{: #fig-source-clock title="Following MIDI Clock"}

{{fig-source-clock}} shows a source that sends Timing Clock also while it is stopped, so its speed is already known at the start.  Otherwise, the first change has to wait until there are 6 intervals.
The cases are those of {{tab-source}}.

# An NTP Server as a Source {#source-ntp}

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

# The Clock of a Computer or of an Audio Output as a Source {#source-audio}

A program that plays something by the precise clock of its computer, such as animations or MIDI messages with a time, can let the timeline follow this clock.
The program is the bridge, and the clock is one that advances evenly and is never set, for example
performance.now() in a web browser.  Such a clock has no agreed beginning.  It is not converted to the time of day; only how far it has advanced since the start is used.

The timeline has Unit 1, or Unit 2 if the tempo is constant and known.  The usual speed v is 1, or the number of quarter notes per minute divided by 60.
With t as the present time and t0 as the time at which the position is p0, both in microseconds, the observation is

~~~
p = p0 + (t - t0) * v
~~~

This clock is usually also the local clock.  Then the observations are exact, D is 0, and nothing has to be measured.  Without the converter,
a timeline that was started once would advance with the shared time base, which runs at a slightly different speed.

## Audio Output {#audio-clock}

An audio output has a clock of its own, which runs at a slightly different speed than the clock of the computer.  Music that is being played
cannot follow another clock without a change of its sound.  Therefore the timeline follows the music.  The bridge is the device that
plays it.

This is only needed for longer pieces of music, where the difference between the two clocks becomes audible.  The Unit and the usual speed are as above.

Many operating systems and programming interfaces tell which point of the audio clock is heard at which time of the clock of
the computer, for example getOutputTimestamp() in {{WEBAUDIO}}.  From such a pair, the audio time a and the time t, both in microseconds, the observation is

~~~
p = p0 + (a - a0) * v
~~~

where p0 is the position of the music that is played at the audio time a0.  If t is not a time of the local clock, it is converted.

* The pair SHOULD be one that describes what is heard.  The time up to which the sound has been computed is not suitable: it is ahead by the latency of the
  output, and it advances in blocks.
* In some implementations the pairs advance in blocks too, and single pairs differ from a straight line by some milliseconds.  J has to be larger than this; otherwise the scatter is taken for jumps.
* The latency that the system knows is already in the pair, so D is 0.  If the output takes longer than the system knows, as some
  wireless loudspeakers do, D is negative: minus the additional latency.
* Observations are also made before the music begins.  Their positions are less than p0.  In this way the whole group knows the beginning in advance.
* When the output pauses, this is case 5 in {{tab-source}}, with the position of the last observation.  Pairs from before the pause are not used afterwards.
* Some systems stop the output after a time of complete silence and go on with another clock.  The pairs then step by some
  milliseconds, without any change of the music.  A bridge SHOULD prevent this, for example with a signal that is too weak to be heard.

# Telling the Delay of a Source {#delay-message}

A bridge often has no screen, while the source knows its own delay or can be told it.  A
source that is connected by MIDI can send the following System Exclusive message to the bridge:

| Octets | Meaning |
|---|---|
| F0 7D 6C 63 | System Exclusive, identifier as in Section 8.3 of {{TALSLT}} (non-commercial use only), "lc" for converters |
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

# Following a Timeline: Sinks {#sink}

A converter for a sink reads the timeline and tells the other system.  With MIDI Time Code and Open Sound Control, if it is known how long the other system takes until its
output is seen or heard, the converter tells everything ahead of time by this latency: it uses the position at the present time plus the
latency.  Like D, the latency is a fixed value.  MIDI Clock is not sent ahead of time in this version.

A converter MUST NOT send MIDI Time Code or MIDI Clock to a source that the same timeline follows, because the two would then follow each other.

A pending next segment is known before it takes effect.  Where the other system can use this, the converter SHOULD announce it, because a system
that is told only at the moment of the change is always late.

MIDI Time Code:
: Only for Unit 1.  The type in {{tab-mtc}} is configured.  A position of 24 hours or more is sent as the remainder after division by 24 hours.  While the Rate is positive, the converter sends the Quarter Frame messages, each at the time at which the position reaches
  it, beginning with piece 0 of a time code with an even frame number.  When the timeline starts, stops, or jumps, it sends one
  Full Message.  Before position 0, nothing is sent.

MIDI Clock:
: Only for Unit 2.  While the Rate is positive, the converter sends a Timing Clock (F8) each time the position reaches a multiple of 1000000 / 24, so
  a change of the tempo needs no message of its own.  When the timeline starts from position 0, Start (FA) comes before the first one.  When it goes on from another position,
  the converter sends Song Position Pointer (F2) with the next sixteenth note, that is, the next multiple of 250000, and Continue (FB), and the Timing Clock messages begin
  at that note.  When the timeline stops or jumps, it sends Stop (FC); after a jump, it goes on as from another position.  Before position 0, nothing is sent.  While the timeline is stopped, no Timing Clock
  is sent, because its state then contains no tempo.  Song Position Pointer counts up to 16383 sixteenth notes and then begins again at 0.

Open Sound Control {{OSC}}:
: The addresses in {{tab-osc}}, where n is the Timeline Number.  Times and positions are in seconds, and all
  numbers are floating-point numbers (f) except where i is given.

~~~
Timeline                 Converter              Other system
                         |                      |
starts from position 0   |--- FA -------------->|
position 0               |--- F8 -------------->|
position 1000000 / 24    |--- F8 -------------->|
                         |       ...            |
stops                    |--- FC -------------->|
                         |                      |
goes on from there       |--- F2 (position) --->|
                         |--- FB -------------->|
next sixteenth note      |--- F8 -------------->|
                         |       ...            |
~~~
{: #fig-sink-clock title="Sending MIDI Clock"}

{{fig-sink-clock}} shows the order of the MIDI Clock messages.

For Open Sound Control, only timelines with Unit 1 are converted.  A rate of 1 is normal speed, that is, the Rate field divided by 65536.

| Address | Arguments | Meaning |
|---|---|---|
| /lslt/n/position | f | position, many times per second |
| /lslt/n/state | i f i | running (1 or 0), rate, Run; after a change, and once per second |
| /lslt/n/next | f f f | an agreed change: time until then, position and rate from then on |
| /lslt/n/start | none | to the converter: run from position 0 at a rate of 1; Run + 1 |
| /lslt/n/stop | none | to the converter: stop at the present position |
| /lslt/n/continue | none | to the converter: run from the present position at a rate of 1 |
| /lslt/n/locate | f | to the converter: go to this position |
| /lslt/latency | f | to the converter: the latency of the program |
{: #tab-osc title="Open Sound Control"}

The transport, for example UDP, and the addresses and ports are configured.

These numbers have 32 bits.  A large position is therefore coarse: in steps of about 0.25 ms after 1 hour and 8 ms after 24 hours.  A timeline that follows an NTP server
with the origin 0 has a position of more than 1.7 billion seconds, which is sent in steps of 128 seconds.  For Open Sound Control, the origin needs to be set close to the time of use, for example to the beginning of the day.

An argument of 0 with start, stop, or continue, as sent when a button is released, is ignored.

Audio output:
: To let a sound be heard at a position, the converter determines the time of the local clock at which the timeline reaches the position, and from the latest pair
  ({{audio-clock}}) the audio time at which the sound has to start.  The latency of the output is then included, except for the part that the system does not know.  The sound has to be planned ahead by more than
  this latency; 100 to 300 ms are suitable.  The converter computes the audio time anew for each sound, because the clocks drift apart.
  If the timeline changes, sounds that are planned for a time after the change are planned again.

Other systems can be connected in the same way.

# Implementation Status {#status}
{:removeInRFC="true"}

This section follows {{RFC7942}}.  There is one experimental implementation, by the author.  It contains all converters of this document and is part of the reference implementation of ta-lslt, available at
<eref target="https://github.com/tadfmac/ta-lslt" brackets="angle"/> under the Apache License 2.0.

* A microcontroller that only sends MIDI Clock over USB as the source ({{source}}), and a wireless microcontroller at the
  other end of the group.  With a computer that only passed the messages on to the bridge, the
  timeline was 1.4 ms late in the median.  With that computer as the bridge it was 0.3 ms late,
  of which about 0.25 ms is the resolution of the display.  In another run with the first arrangement, it was
  1.2 ms late without a value for D, and 0.2 ms late after the source had told a delay of 1.15 ms ({{delay-message}}).
* MIDI Clock produced from a timeline was tested with a simulated receiver: the messages were at the positions of the timeline,
  also while the tempo was being changed.  With a
  synthesizer connected by USB, the arpeggiator followed changes of the tempo that were made in the group.  At 131 quarter notes per minute, it ran at 131.3 over 25 seconds, while
  a wireless device of the group was at 131.0.  Whether the difference comes from the synthesizer was not determined.
* With the clock of the computer as the source, and without an audio output, the timeline in two devices of a group simulated in a browser was within 0.1 ms of this clock in one browser, and within 0.3 ms in two others, where this clock can only be read in steps of 1 ms.
* With the same source, a microcontroller connected by USB-MIDI followed the timeline and sent a Note On every half second.  In one browser, in runs of up to 60 seconds, these messages arrived 0.1 ms after the time of the computer's clock in the median, and at most 0.6 ms after it.
* The audio output as the source was first tested in one browser on one computer with its built-in loudspeakers.  The pairs agreed with a straight line within 0.1 ms, while the time up to which sound had been computed differed from
  it by 3 to 11 ms, depending on the size of the blocks.  Two devices of a group simulated in the browser
  were within 0.3 ms of the pairs.  After 30 seconds of complete silence, the pairs stepped by 4 to 20 ms; with a signal of -100 dB they did not.  Whether the pairs
  agree with the sound in the air was not measured.  Wireless loudspeakers were not tested.  In two other browsers on the same computer, the pairs
  differed from a straight line by at most 0.5 and 3.6 ms.  In the latter, with J = 3 ms, the scatter was taken for jumps and the timeline moved within a range of 4.4 ms; when the recorded pairs were
  replayed with J = 6 ms, the range was 0.9 ms.

# Security Considerations {#security}

The considerations of {{TALSLT}} apply.  A converter extends them to the other system: whoever can send to it, for example by Open Sound Control, can change the timelines
that it serves.  It SHOULD accept messages only from the configured system.

# IANA Considerations {#iana}

This document requests no action from IANA.

--- back

# Change Log
{:removeInRFC="true"}

* 0.0.1 (2026-12-31): first version.  The text was Section 9 of the ta-lslt draft up to version 0.0.14.  Added the production of MIDI Clock
  from a timeline.
* 0.0.2 (2027-01-01): the implementation is published ({{status}}).  Nothing else changes.
* 0.0.3 (2027-01-01): added the clock of a computer and that of an audio output as sources ({{source-audio}}), audio outputs as a sink ({{sink}}), and the use of arrival times told by the operating system.

# Acknowledgments
{:numbered="false"}

This document was written with the help of an AI
coding assistant.
