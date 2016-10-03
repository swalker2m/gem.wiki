# Event Log

## Sequences and Dataset Labels

We're currently limited to a single sequence per observation, but this is far from ideal.  In particular a commonly mentioned goal is to support both acquisition and science sequences in a single observation, sharing all other details such as target, guide stars, etc.  Yet support for multiple sequences poses a compatibility problem because as soon as there exists more than one sequence, a way to distinguish sequences is necessary. Currently dataset labels consist of the following parts:

````
PROGID-OBSERVATION#-DATASET#
````

where the `PROGID` has its own internal fields and the `DATASET#` has a minimum of 3 digits with leading zeros as necessary.  For example, Gemini North 2017A queue program 1, observation 2, dataset 3 is represented with

````
GN-2017A-Q-1-2-003
````

Presumably countless python-based (i.e., maintenance-challenged) scripts have been written assuming that format.  If we introduce some kind of sequence identification between the observation number and the dataset number, they will all need to be updated.

Now add to this complexity new instruments that will generate multiple (maybe even an *unknown* number of) datasets per sequence step.  My conclusion is that either the familiar dataset label has to change or else we give up on the idea of mapping datasets to individual sequence steps via the dataset label itself.  I'll assume that, unfortunately, the label format is fixed in stone and a query will have to be performed if we want to map that to a particular step in a particular sequence of an observation.

## Execution Event Hierarchy

In today's model all execution events have a timestamp but particular types of events have other associated data. The first split in the hierarchy are events associated with a particular observation vs. general events.

### General Events

Currently the only "general" events concern marking idle time along with a specific open-format (`String`) reason for the idle time.  I don't believe this is used today because we don't even have a place to store an event that is not tied to an observation.  It does seem useful though, particularly if we ever want the event log to serve as the data backing the actual nighttime observing log that is mailed every morning.

I can envision a log-keeping application adding general events to record

* weather, including a message like "Cannot find the guide star either. Thick clouds. Waiting for conditions to improve."
* faults, along with a fault report number, time loss, and a note
* random comments

Tables for each type of event?

### Observation Events

Observation events are all tied to specific observations.  We might split these into two general kinds -- timestamp, obsId, type vs. dataset start/stop which will also need to reference observation/sequence/step number/dataset number.

To be continued ....