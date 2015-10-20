# Overview

Game Scripts are a concept introduced to support scripted functionality in a game.

A Game Script is:
* A series of triggered Game Events
* Timed against a Game Clock to occur at specific instances in time after the start of the script
* Predefined by some game system as a contained definition
* Executable as needed by:
   * An owning system per its own rules
   * A Game Event (belonging to another Game Script, most likely)
   * A binding as a Game Behavior
* Usable for cases such as:
   * Game cut scenes
   * Automated dialog sequences
   * Extended duration behaviors for user input (i.e. a fighting combo)

# Detailed Design

## Game Script

A Game Script will contain a unique ID and an ordered (by Game Script Event Frame Key in ascending order, then arbitrarily) list of Game Script Event objects.

A Game Script also houses functionality to "execute" which causes an Execution Instance of the Game Script to be initialized.  Within an Execution Instance a Start Frame Key, which acts as the temporal origin of an Instance, is initialized for the Instance based on the Master Frame Clock.  All Instances are tracked against a unique Execution Instance ID within the Game Script.

A Game Script must be registered with one of the Kernel's active Game Scripts Managers to be executed.

Once registered, a Game Script will be processed on each Game Iteration.  The Start Frame Key for an Execution Instance will be used in conjunction with the Master Frame Clock to determine relevant Game Script Events on each Iteration.  All appropriate Game Script Events found for a given Iteration will be triggered accordingly.

## Game Script Event

A Game Script Event contains a Frame Key, an optional Duration, an Actor, and a set of Behaviors for the Actor

### Frame Key

A Frame Key is an integer value denoting the frame at which the Event should trigger.  This will be done via the Master Frame Clock  normalized to an origin defined by the Start Frame Key contained within the Game Script Instance.  If an Event has a Frame Key equal to or greater than the normalized Frame Clock value the Event will trigger.

### Duration

A Duration may be defined for a Game Script Event to enable an Event to perpetuate for a limited number of Iterations.

If defined, not only will the Frame Key be checked, but also the normalized Frame Clock will be compared to the Frame Key plus the Duration to see if its value overlaps the window defined by the Duration.  If the Iteration is within the Duration's window, the Event will repeatedly be triggered on each Iteration (once only in each Iteration) as long as this holds true.

A Duration may also have a special indefinite value, denoted by -1, indicating once the execution has begun it will perpetuate through the life of the Game Script, as long as the Game Script is active.  Such a value bypasses a Frame Clock comparison completely to optimize performance.

### Actor

The Game Script Event has a single Game Script Event Actor which acts as the focus of all associated Behaviors.

### Behaviors

The Behaviors of a Game Script Event consist of an ordered (in order as defined during association with the Event) list of Game Script Event Behaviors.

## Game Script Event Actor

A Game script Event Actor is typically a Game Object, but in the future other objects may be supported.  It acts as the focus of a Behavior in a Game Script Event and a Behavior is said to be performed by an Actor.

An example of this might be a Game Object with a Renderable Feature and a Resource Library Feature containing a Sprite Resource of a character.  This Game Object could be the focus of any movement, animation, or other similar potential Behaviors for a given Event within a Game Script.

## Game Script Event Behavior

A Game Script Event Behavior is typically a Game Object Behavior, but in the future other objects may be supported.  A Behavior defines some action that should occur in an Event for a given Actor as part of a Game Script.

An example of this might be a movement Behavior that causes a Renderable Feature enabled Actor to move 10px to the left when the Event is triggered during a Game Script's execution.

# Notes
* Game Scripts need to be implemented still!
* A corollary to Game Scripts will be [[PixelCatScript]] (shorthand [[PCScript | PixelCatScript]]), a scripting language and interpreter that will, in part, support defining Game Scripts.  This will provide a convenient and simple mechanism for writing Game Scripts out in a simple pseudo-code like format.  These scripts, when loaded and interpreted by the [[PixelCat Engine | PixelCatEngine]] as part of game run-time processing, will result in fully functional and game code usable Game Scripts being generated and injected into the application.