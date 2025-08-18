# Tempera. Software Requirement Specification

## Conventions

Property names are given in camelCase. An implementation for a specific programming language implies using appropriate style of coding, e.g. snake_case for Python.

Technical properties such as `id` or `createdAt` are omitted from descriptions of object structures. Appropriate technical properties should be suggested at the implementation stage.

A field or property is declared as mandatory unless it is explicitly declared as optional.

## Definitions

**Background item:** An _item_ representing an epoch or a continuous state which is a circumstance significant for the _target items_ of the same _timeline_. For example, if the _target items_ correspond to Greek philosophers, the _background items_ could correspond to wars. Think of wide half-transparent strips crossing the _timeline_ from top to bottom.

**Hashtag:** A string label that can be assigned to a _target item_. Think of tags and hashtags in social networks. For example, if the _target items_ correspond to philosophers, the _hashtags_ could correspond to philosophical schools.

**Initial margin:** The _time span_ during which an _item_ arose. 

**Item:** An entity representable in a _timeline_. An entity can designate a person, species, historical event, or another phenomenon that arises during a specific _initial margin_ and ceases later during a specific _terminal margin_. 

**Lifespan:** A continuous period of time spanning from the _initial margin_ to the _terminal margin_.

**Moment:** A point on the time axis corresponding to the middle of a certain period. For example, 256 BC is the middle of that year, while 2015-07-14 is the middle of that day. 

**Time span:** A continuous period of time spanning from its _initial moment_ to its _terminal moment_.   

**Reader:** A user who intends to understand and compare _target items_ from a chronological perspective.

**Scale:** A continuous period of time that includes the lifespans of all _target items_ and is split into regular units. Think of a ruler with moments written instead of centimeters or inches.   

**Target item:** An _item_ directly attracting the attention of readers. For example, if a _timeline_ is dedicated to dinosaurs, each _target item_ corresponds to some species. Think of the bars in a Gantt chart.

**Taxonomy:** A tree or a forest that allows _hashtags_ to be organized hierarchically. 

**Temporal precision:** The _time span_ representing the uncertainty in determining the exact _moment_ when an _item_ arose or ceased. For example, if a dinosaur species is known to have gone extinct "65 million years ago ± 2 million years," the _temporal precision_ is 4 million years (the total span from 63 to 67 million years ago). Think of _temporal precision_ as the thickness of a point when visualized on a _timeline_.

**Terminal margin:** The _time span_ when an _item_ ceased.  

**Timeline:** A chart that allows a _reader_ to perceive the _items_ arranged chronologically.

## Data Types and Structures

### Moment

A _moment_ is a value representing a point on the time axis.

The following properties are definitive for the time axis:
- Time scale type
- Temporal precision

The _time scale type_ defines the following properties:  
- Applicable temporal measure units
- Starting point
- Available directions

_Applicable temporal measure units_ define the set of time units that can be used to express _moments_ within the time scale.

| Unit Category | Description | Examples |
|---------------|-------------|----------|
| Calendar units | Standard calendar-based time units | years, months, days |
| Deep time units | Powers of 10 of years for geological scales | billions, millions, thousands |
| Fine units | Precise subdivisions of time | years, months, hours, minutes, seconds, and progressively smaller fractional units |

The choice of applicable units establishes the fundamental building blocks for constructing _moment_ values and determines the granularity at which temporal events can be represented and compared.

A _starting point_ establishes the reference origin from which all _moments_ on the time axis are measured.

| Starting Point | Description |
|----------------|-------------|
| 01.01.0001 | A fixed historical date serving as an absolute reference |
| Now | The current moment, creating a relative reference that shifts with time |
| The initial moment of some process | A domain-specific starting point tied to the beginning of a particular phenomenon or event sequence |

All _moments_ are calculated as distances or positions relative to this starting point, which serves as the fundamental reference for the entire temporal framework.

_Available directions_ determine the temporal orientations in which _moments_ can be expressed relative to the starting point.

| Direction | Description |
|-----------|-------------|
| BC and AD | Bidirectional system allowing movement both backward and forward from a fixed historical reference |
| To future | Unidirectional system extending only toward upcoming events |
| To past | Unidirectional system extending only toward previous events |
| To past and to future | Bidirectional system extending in both directions from the starting point |

The available directions constrain the range of temporal relationships that can be represented and establish the navigational possibilities within the _timeline_.

The following types of timing are available for the time axis:
- Chronological time
- Geological time
- Relative time

_Chronological time_ represents the standard calendar-based temporal framework used for human history and contemporary events. 

The following temporal measure units are applicable for the chronological time: 

- calendar units 
- fine units not less than milliseconds 

The starting point for the chronological time is January 1, 0001 AD. 

The following directions are available for the chronological time:
- BC and AD

_Geological time_ represents the deep temporal framework used for Earth's history, biological evolution, and cosmic events. 

The following temporal measure units are applicable for the geological time:

- Deep time units
- Chronological units

The starting point for the geological time is Now.

The following directions are available for the geological time:
- To past
- To future
- To past and to future

_Relative time_ represents a process-centered temporal framework where events are measured relative to a specific phenomenon or sequence.

The following temporal measure units are applicable for the relative time:
- Fine units

The starting point for the relative time is the initial moment of some process.

The following directions are available for the relative time:
- To future

When a moment is denoted without explicit temporal precision, the precision defaults to the minimal temporal measure unit present in the denotation.

For example:
- The moment "290 BC" implicitly represents the middle of the year 290 BC with a _temporal precision_ of one year, meaning the actual point lies within the interval from the beginning to the end of that year.
- The moment "25.04.2025" implicitly represents the middle of April 25, 2025 with a _temporal precision_ of one day, meaning the actual point lies within the interval from the beginning to the end of that day.
- If explicit temporal precision is provided, such as "250 million years ago ± 10 million years," the actual point in time lies somewhere within the interval from 240 to 260 million years ago.

### Time Span

#### Time Span Subtypes

A _time span_ is an object that can be one of the following:
- A single moment
- A pair of moments

#### Time Span With One Moment

A time span with one moment contains the properties listed below. 

| Property   | Type   | Meaning
|------------|--------|--------
| `earliest` | Moment | A single moment treated as both the earliest and the latest

#### Time Span With Two Moments

A time span with two moments contains the properties listed below. 

| Property   | Type   | Meaning
|------------|--------|--------
| `earliest` | Moment | A moment treated as earliest one
| `latest`   | Moment | A moment treated as latest one

### Margin

A _margin_ is an object that may be one of the following:
- Time span
- `unbounded`, which is a special value

The special value `unbounded` is interpreted as negative infinity for initial margins and as positive infinity for terminal margins.

### Item

An _item_ is an object that contains properties listes below.

| Property         | Type   | Req. | Default       | Meaning
|------------------|--------|------|---------------|-----------------------------------
| `wordingFull`    | String | Yes  |               | The full name or title of the item
| `wordingShort`   | String | No   |               | A short name or title of the item
| `shortDesc`      | Text   | No   | `wordingFull` | A short description of the item
| `urlDesc`        | URL    | No   |               | Points to a descriptive resource, e.g., a page in Wikipedia
| `initialMargin`  | Margin | No   | `unbounded`   | The initial margin of the item
| `terminalMargin` | Margin | No   | `unbounded`   | The terminal margin of the item