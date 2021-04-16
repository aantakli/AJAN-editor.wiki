## General

An Agent-Template is a collection of [[Behaviors| Behaviors]], [[Endpoints | Endpoints]], [[Events | Events]] and [[Goals| Goals]]. Your Agent will behave according to those you configure here. To get a deeper technical understanding on what an Agent-Template is, have a look at the [AJAN-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/2-AJAN-Agent-Template).

## UI
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Main%20Page.png|alt=Agent Template]]
*Everything marked in red is mandatory, everything marked in orange is optional*
1. [[URI | Agents-Tab#URI]]
2. The name of your Agent _(can be any String)_
3. (Optional) A single already defined [[Initial Behavior| Behaviors#Initial Behavior]] 
4. (Optional) A single already defined [[Final Behavior | Behaviors#Final Behavior]] 
5. A list of one or more [[Behaviors | Behaviors]]
6. A list of one or more [[Events | Events]] and [[Goals| Goals]] **! Note that your Events/Goals are set correctly or your template won't instantiate. This means that you must select at least each event/goal used by the endpoints and behaviors selected in the agent template** 
7. A list of one or more [[Endpoints | Endpoints]] **! Note that your Endpoints are set correctly or your template won't instantiate** 