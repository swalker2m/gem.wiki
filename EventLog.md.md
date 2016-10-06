# Event Log

Notes on sequence event log modeling. 

## Sequences and Dataset Labels

In today's model we're limited to a single sequence per observation, but this is far from ideal.  In particular a commonly mentioned goal is to support both acquisition and science sequences in a single observation, sharing all other details such as target, guide stars, etc.  Yet support for multiple sequences poses a compatibility problem because as soon as there exists more than one sequence, a way to distinguish sequences is necessary. Currently dataset labels consist of the following parts:

````
PROGID-OBSERVATION#-DATASET#
````

where the `PROGID` has its own internal fields and the `DATASET#` has a minimum of 3 digits with leading zeros as necessary.  For example, Gemini North 2017A queue program 1, observation 2, dataset/step 3 is represented with

````
GN-2017A-Q-1-2-003
````

Presumably countless python-based (i.e., maintenance-challenged) scripts have been written assuming that format.  If we introduce some kind of sequence identification between the observation number and the dataset number, they will all need to be updated.

Now add to this complexity new instruments that will generate multiple (maybe even an *unknown* number of) datasets per sequence step.  My conclusion is that either the familiar dataset label has to change or else we give up on the idea of mapping datasets to individual sequence steps via the dataset label itself.  I'll assume that, unfortunately, the label format is fixed in stone and a query will have to be performed if we want to map that to a particular step in a particular sequence of an observation.

Nevertheless a sequence id is necessary.  It isn't clear if acquisition vs. science are the only kinds of sequences that need to be supported, whether there can be multiple science sequences, etc.  I'll assume for now an open `String` that can contain anything except hyphen characters, `-`, since they are field separators in our labels.

````scala
package gem

import scalaz._
import Scalaz._

object Sequence {

  trait Id {
    def oid: Observation.Id
    def name: String
  }

  object Id extends ((Observation.Id, String) => Option[Sequence.Id]) {
    def apply(o: Observation.Id, n: String): Option[Sequence.Id] =
      !(n.contains('-') || "" === n.trim) option new Sequence.Id {
        override val oid: Observation.Id = o
        override val name: String        = n.trim

        override def toString: String =
          s"${oid.toString}-$n"
      }

    def fromString(s: String): Option[Sequence.Id] =
      s.lastIndexOf('-') match {
        case -1 => None
        case  n =>
          val (a, b) = s.splitAt(n)
          Observation.Id.fromString(a).flatMap { Id(_, b.drop(1)) }
      }

    def unsafeFromString(s: String): Sequence.Id =
      fromString(s) | sys.error(s"Malformed Sequence.Id: $s")

    def unapply(arg: Id): Option[(Observation.Id, String)] =
      Some((arg.oid, arg.name))
  }

}
````

For now I'll posit the future existence of a dataset table with columns sequence_id, step_number, and dataset_label.  For new instruments there may be multiple dataset labels per sequence step.  Presumably the seqexec (?) will populate the dataset table as datasets are created or inform a "wdba" like process of the datasets as they are created in a new event type.

## Observation Execution Events

In today's OCS, the tcc and seqexec send observation execution events to an intermediary process called the "wdba" as they slew to targets and execute sequences.  Perhaps in the future these tools will write directly to the database?  At any rate, all the events share a timestamp and an observation id but some types of events need additional information.  In the multi-sequence future, the observation id should be replaced with a sequence id for all (or maybe just most) events.

These event types correspond, roughly, to what we have today:

````scala
package gem

import java.time.Instant

object EventLog {
  sealed trait Event {
    def timestamp: Instant
    def sid: Sequence.Id
  }

  case class EventStartSlew(    timestamp: Instant, sid: Sequence.Id) extends Event
  case class EventEndSlew(      timestamp: Instant, sid: Sequence.Id) extends Event
  case class EventStartVisit(   timestamp: Instant, sid: Sequence.Id) extends Event
  case class EventEndVisit(     timestamp: Instant, sid: Sequence.Id) extends Event
  case class EventStartSequence(timestamp: Instant, sid: Sequence.Id) extends Event
  case class EventEndSequence(  timestamp: Instant, sid: Sequence.Id) extends Event


  case class EventPauseObserve(   timestamp: Instant, sid: Sequence.Id, why: Option[String]) extends Event
  case class EventContinueObserve(timestamp: Instant, sid: Sequence.Id, why: Option[String]) extends Event
  case class EventAbortObserve(   timestamp: Instant, sid: Sequence.Id, why: Option[String]) extends Event
  case class EventStopObserve(    timestamp: Instant, sid: Sequence.Id, why: Option[String]) extends Event

  case class EventStartIntegration(timestamp: Instant, sid: Sequence.Id, step: Int) extends Event
  case class EventEndIntegration(  timestamp: Instant, sid: Sequence.Id, step: Int) extends Event
}
````

Here I replaced "dataset" start/end events with "integration" start/end keeping in mind that multiple datasets may be produced for each step.  As indicated by vertical whitespace there are three categories of events.  Correspondingly, I assume there will need to be three tables to store them (?).

### Observe Stage Events

These events 

In addition some `ENUM` types will be necessary.

### Event Lifecycle

Long running actions are associated with a pair of events, one to mark the `Start` and one for the `End`.

````
CREATE TYPE evt_lifecycle AS ENUM (
    'Start',
    'End'
);

ALTER TYPE evt_lifecycle OWNER TO postgres;
````



The 