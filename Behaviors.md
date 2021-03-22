## General
AJAN knows three types of Behaviors, the general Behavior, [Initial Behavior](#Initial-Behavior) and [Final Behavior](#Final-Behavior). In general behaviors define what your Agent will do under certain conditions. To get a deeper technical understanding on what a behavior is, have a look at the [AJAN-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/3-SPARQL-Behavior-Tree).

## UI
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Behaviors.png|alt=Agent Template]]
*Everything marked in red is mandatory, everything marked in orange is optional*
1. [[URI | Agents-Tab#URI]]
2. The name of the behavior _(can be any String)_
3. Define an additional Type for your RDF Graph *(Only needed for general Behavior)*
4. Requires is a String you can use to give additional information about what the trigger (5.) will need to provide to the tree (6.) in order for it to run correctly *(Only needed for general Behavior)*
5. Triggers is a list of [[Events | Events]] and [[Goals| Goals]] the current behavior will be executed by. *(Only needed for general Behavior)*
6. The Linked [[Behavior Tree| Behaviors-Tab]] is the tree which will be executed by this behavior. The tree will have access to all data of the event this behavior was triggered by.

## Initial Behavior
Works similar to the general Behavior, but has no triggers, as it only gets triggered on Agent creation.

## Final Behavior
Works similar to the general Behavior, but has no triggers, as it only gets triggered prior to Agent deletion.