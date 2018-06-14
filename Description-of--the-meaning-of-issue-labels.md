Labels for issues are grouped in groups by their prefix.

Here we describe the intended purpose for each group.

## Type
Every issue should be assigned with a `type` label, to tell the level of "urgency" and required discussion. These are  prefixed by an integer to ease agreement on their sorting. The simplest and potentially fastest to represent have low integer values (e.g.: `type/0-minor-fix` should require almost no discussion and should me merged ASAP, `type/2-needed-feature` is a new feature, but without which the functionality of the API is going to be very limited, `type/4-proposal` is just a proposal and needs probably quite some discussion, ...).

## Status
For issues that involve discussion on specifications, one status issue should be assigned, referencing the current state of the discussion.

## Events
Labels to reference issues discussed during one of the official OPTiMaDe events.

## Topic
Each issue can have one or more `topic` label. Ok to add new labels (with description!) if a topic label does not yet exist.

## Misc
Other labels (typically defined by GitHub), like `duplicate`, `wontfix`, ...