## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/HandleEvent"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/HandleEvent.png" width="200"></a>

Simulates all following nodes and saves the results.

Further explanation on this Leaf can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Events#sparql-bt-handle-event).



## UI
Contains [Leaf Base UI](https://github.com/aantakli/AJAN-editor/wiki/Leaves#base-properties-ui) 

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/HandleEvent_Properties.png" width="600" alt="Additional HandleEvent UI">

 * *Construct Query* - Query on the result of the Event. This node fails if the result was empty or the result was no the expected one. If you want to save the raw result, please leave the Query field empty .Can be edited by clicking <img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Agents/Icons/Edit%20Icon.png" width="25" height="25">. If you want to learn more about this Editor read more about it [here](https://github.com/aantakli/AJAN-editor/wiki/Leaves#editor)
     * *Target Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase the result of this Event should be saved in
    * *Query* - You can quick edit your RDF Query if you do not want to open the editor

## Node Definition

```TTL
:HandleEvent nd:class nd:Leaf;
	nd:name "Handle Event";
    nd:labelType nd:Dynamic;
    rdfs:label "DefaultHandleEvent";
    nd:type bt:HandleEvent;
    nd:style [
        a nd:StyleDef;
        nd:color "#d3ff6d";
        nd:shape nd:Roundrectangle;
        nd:padding "900%";
        nd:paddingTo "width";
        nd:icon "handle-event.png";
    ];
	nd:parameter [
        a nd:Parameter;
        nd:mapsTo ajan:event;
        nd:input nd:EventGoal;
        nd:title "Event/Goal";
    ];
	nd:parameter [
        a nd:Parameter;
        nd:mapsTo bt:validate;
        nd:title "Construct Query";
        nd:input nd:Query;
        bt:originBase "false";
        bt:targetBase "true";
        nd:type bt:ConstructQuery;
    ]
.
```