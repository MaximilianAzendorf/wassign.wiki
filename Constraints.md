wsolve allows you to specify additional conditions that the solution must satisfy.

# Syntax

Additional constraints are expressed as a relation between to "things" and always of the form

    [accessor|number] [relation] [accessor|number]

## Accessors

Accessors allow you to formulate what "things" you want to relate to each other. These things can be:

### Slots, Events, Persons (primary accessors)

You can specify Slots, Events and Persons with an accessor of the form `[slot|event|person] [[name]]` (these are called "primary accessors"). For example, `event [Yoga for Beginners]` is an accessor for an event named "Yoga". If the type (slot, event or person) is unambiguous (e.g. if there is no slot or person named "Yoga") you can omit the type descriptor; you can then just use `[Yoga for Beginners]` instead of `event [Yoga for Beginners]`.

You also do not have to always write the full name. As long as it is unambiguous, you can just use the first word of the name. For example, instead of accessing a person with `person [Hans Kristoffersen]` you can just write `person [Hans]` (or even just `[Hans]`). 

This is especially useful if you prefix all you events, persons and slots with an ID. Instead of then writing e.g. `event [E3 How to hold an event]` you can just write `event [E3]` (or `[E3]`). 

### Secondary accessors

Secondary accessors are prefixes to primary accessors and are of the form

    [events|slot|participants|size] of [primary-accessor]

These are possible secondary accessors:

* `events of [person-accessor]`: This is an accessor that accesses a list of the events that a person was assigned to. Example: `events of person [Hans]`.
* `slot of [event-accessor]`: This is an accessor that accesses the slot a workshop was scheduled to. Example: `slot of event [Yoga]`.
* `participants of [event-accessor]`: This is an accessor that accesses a list of participants that where assigned to an event. Example: `participants of event [Yoga]`.
* `size of [slot-accessor]`: This is an accessor that accesses the size (the number of scheduled events) of an slot. Example: `size of event [Morning]`.

## Relations

These are possible relations between accessors and their accepted types for the left and right hand accessors (`X` is a placeholder for a single type):

* `[X]  is  [X]`: Equality (Alternatives: `=`, `==`)
* `[X]  !=  [X]`: Non-equality (Alternative: `<>`)
* `[number]  <, >, <=, >=  [number]`: Number comparison (note that equality and non-equality are also supported on numbers)
* `[List of X]  contains  [X]`: Containment (Alternative: `contain`)
* `[List of X]  subset  [List of X]`: Subset relation
* `[List of X]  superset  [List of X]`: Superset relation

On top of that, all relations can be negated by appending or prepending `not` (e.g. `is not`, `not subset`). *Note that negation of sub- and superset relations is currently not supported.*

## Examples

Examples are written without any shorthands as described for primary accessors to avoid confusion.

* `events of person [Hans] not contain event [Yoga]`: *Hans* must not be assigned to the event *Yoga*.
* `size of slot [Morning] < 5`: The slot *Morning* must contain less than 5 events. 
* `events of person [Hans] = events of person [Jane]`: *Hans* and *Jane* are assigned to the same events.
* `slot of event [Yoga] != slot of event [Meditation]`: The event *Yoga* has to be in a different slot than *Meditation*.
* `participants of event [Yoga I] superset participants of event [Yoga II]`: All participants that are assigned to the event *Yoga II* are also assigned to the event *Yoga I*.

# A word on performance

Generally speaking, each constraint will reduce the performance of wsolve. The magnitude of this effect is hard to estimate and greatly depends on the structure of the input data and the structure of the constraints. Often, constraints don't have a noticeable impact on the computing speed, but keep in mind that if wsolve is unable to find a good solution in a reasonable timeframe, it may be because of additional constraints.

Also note that contradicting constraints (or generally constraints that are impossible to satisfy) are not directly detected and will simply cause wsolve to not find a solution.

## Background

Constraints regarding event scheduling limit the number of valid schedulings (or even cause the inexistence of one), which in turn worsens the speed at which wsolve will optimize the solution.

Other constraints can introduce interger variables into the generated MIP problem which is used by wsolve to calculate optimal assignments fo a given scheduling (more on that under [Algorithm](Algorithm)). Solving a MIP problem is inefficient and may be even infeasible if there are many integer variables.