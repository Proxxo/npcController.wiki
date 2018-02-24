# Definition of "quest"
A quest is a story that a player experiences by interacting with a number of npcs that are located anywhere in the world or are spread across several words.

Each npc tells a part of the story by small text messages that divides the whole story into small pieces.

An interaction can be an approach to a npcs location, a click on a npc or a chat message adressed to a npc. After each interaction typically a reaction of a npc follows. This may be a message, that tells a part of the story, a withdraw of or deposit on the players bank account, a teleport of the player to a new location or anything else that contributes to the narration of the story.

Sometimes the story flow requires the player to fulfill certain conditions before a specific part of the story can be enrolled. This can be the requirement to have talken to one certain npc before going on to talk to the next npc, for example.

# The Idea
So a quest consists of the following elements:
* Small story pieces
* Player interactions (like clicking on an npc)
* Npc actions (like chat messages)
* Conditions (like ownership of some achievement)

A quest can therefore be formulated by state machines, where each state machine is associated with a npc and each state corresponds to a small piece of the story. The story flow is modelled by transitions between the states. Whenever a state is activated, a npc action in form of a activity is executed. Player interactions are triggering transitions and make the story play. Conditions on these transitions enable an even higher level of complex flow control of the story.

See [[Example|Example]].