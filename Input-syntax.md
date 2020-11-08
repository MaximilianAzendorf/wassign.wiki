Input files can either be wsolve-specific input files or regular CSV files.

# wsolve-specific input files

_A note on names: Names (of slots, events etc.) in the input must not contain these characters:_ `:,[]`.

wsolve-specific input files have to follow a certain format. Below you see an example input file:

    (slot) Morning
    (slot) Afternoon
     
    (event) How to hold an event: 2-5
    (event) Yoga: 2-6 [optional]
    (event) Introduction to wsolve: 3-4 [2 parts, fixed John Doe, fixed Richard Roe]
     
    (person) John Doe:       1 3 2
    (person) Jane Adams:     2 1 3
    (person) Richard Roe:    3 1 2
    (person) Joe Bloggs:     3 1 2
    (person) Thomas Roberts: 1 3 2
    (person) Ben Dover:      2 1 3 
    
    (constraint) slot of [Yoga] is not [Morning]

There are four types of lines in an input file:

##### Slot descriptions

Slot descriptions begin with `(slot)`, followed by a name (see below on naming restrictions). If you do not specify a slot, wsolve will assume that all events are happening in a single "slot" and will skip the scheduling solver, just calculating an assignment.

##### Event descriptions

Event descriptions begin with `(event)` and have to follow the following syntax:

    (event) [event-name]: [min-participants]-[max-participants]

or

    (event) [event-name]: [min-participants]-[max-participants] ([list of options])

Explanation for the individual placeholders:

* `event-name`: The name of the event (see below on naming restrictions).
* `min-participants`, `max-participants`: The minimum and maximum number of persons that can be assigned to this event.
* `list-of-options` (optional): A comma-separated list of zero or more options:
  - `n parts`: This event has multiple parts, meaning that it will occupy *n* consecutive slots. Internally, the workshop will be transformed into *n* workshops and appropriate constraints.
  - `optional`: This event is optional, meaning that it does not have to take place. wsolve is free to discard it and not schedule it at all.
  - `fixed person-name`: The person `person-name` has to be assigned to this event. This option is just a shorthand for a constraint of the form `participants of [event-name] contain [person-name]`.

##### Person descriptions

Person descriptions begin with `(person)` and have to follow the following syntax (see below on naming restrictions): 

    (person) [name]: [preference for event n]{N times}

Preferences are positive integers and *N* is the number of events, so for each person there is a preference for every event. The preferences are given in the order in which the events appear in the input.

##### Constraint descriptions

You can specify additional constraints which the scheduling and/or assignment solution have to satisfy. A constraint line has to follow the following syntax (see below on naming restrictions):

    (constraint) [constraint]

For more information on constraints see [Constraints](Constraints).

# CSV files

An alternative to specifying persons and their preferences with the syntax above are CSV files. As you can specify multiple input files, you can write slot, event and constraint descriptions in one file using the syntax above while providing another file in ordinary CSV format (comma-separated cells, newline-separated rows) for specifying persons.

For example, this section of the introductory example above

    (person) John Doe:       1 3 2
    (person) Jane Adams:     2 1 3
    (person) Richard Roe:    3 1 2
    (person) Joe Bloggs:     3 1 2
    (person) Thomas Roberts: 1 3 2
    (person) Ben Dover:      2 1 3 

could also be provided as a separate CSV file like this:

    John Doe,1,3,2
    Jane Adams,2,1,3
    Richard Roe,3,1,2
    Joe Bloggs,3,1,2
    Thomas Roberts,1,3,2
    Ben Dover,2,1,3

Note that the CSV file must *not* contain a header line.