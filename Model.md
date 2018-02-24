The model consists of a core part that contains the definition of the basic elements of the State Machines on the one hand and on the other hand a number of specialized parts that contain classes for concrete Actions and Conditions.

![](https://raw.githubusercontent.com/Proxxo/npcController/master/doc/wikiImages/model.png)

For every npc, a `NPCStateConfig` object is defined that holds a list of `State`s.

Each `State` can have multiple `Action`s defined that are executed whenever the `State` is activated.

The `State`s are connected with each other over `Incoming` and `Outgoing` `Transition`s.

Each `Transition` is triggered by a `Trigger` and can have multiple `Condition`s defined that need all to be fulfilled to let the `Transition` be fired.