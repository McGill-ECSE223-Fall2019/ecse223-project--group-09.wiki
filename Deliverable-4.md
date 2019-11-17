The following diagram describes the initialization aspect of the state machine:

The state machine starts in the __Idle__ state.
During this time, we fill in the associations it needs
(such as the current game and the player).

After the necessary information has been provided to the state machine,
we trigger the _Initialize_ event that causes the state transition to __Playing__.

With the auto-transitions defined on regions __Horizontal__ and __Vertical__,
the state machine transitions into the correct states in the orthogonal regions of __Playing__.

![](https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-09/blob/development/photos_for_documentation/pawn-sm-initialization.png)

-----

The following diagram only deals with the single tile move aspects of the state machine:

The states in the __Horizontal__ region only handles upwards and downwards movement.

The states in the __Vertical__ region only handles leftwards and rightwards movement.

If the move is legal, the move will be performed to the current game,
and the state machine will transition into the __Finished__ state.

![](https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-09/blob/development/photos_for_documentation/pawn-sm-move.png)

-----

The following diagram only deals with the far jump aspects of the state machine:

The states in the __Horizontal__ region only handles upwards and downwards jumps.

The states in the __Vertical__ region only handles leftwards and rightwards jumps.

If the jump is legal, the jump will be performed to the current game,
and the state machine will transition into the __Finished__ state.

![](https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-09/blob/development/photos_for_documentation/pawn-sm-far-jump.png)

-----

The following diagram only deals with the lateral jump aspects of the state machine:

Unlike the previous two diagrams,
the events are handled by the __Horizontal__ and __Vertical__ region directly
as opposed being handled by the states inside each regions.

Notice it seems like each event is handled twice (for example: jump-up-left and jump-left-up).

These are actually testing for two different scenarios:

|   | a | b | c |
|---|---|---|---|
| 3 |   |   |   |
| 2 |   | O |   |
| 1 |   |   |   |

If __O__ is where the pawn of the current player is located, then:

*  jump-up-left would check if b3 cannot be navigated to then see if a3 can be navigated to.
*  jump-left-up would check if a2 cannot be navigated to then see if a3 can be navigated to.

If the jump is legal, the jump will be performed to the current game,
and the state machine will transition into the __Finished__ state.

![](https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-09/blob/development/photos_for_documentation/pawn-sm-lat-jump.png)

-----

For all above cases, if the move was illegal, then the state machine does not perform any transitions and remains in the __Playing__ state.

The __Finished__ state has an entry action which causes the current player (of the model) to be switched.