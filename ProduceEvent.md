## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/ProduceEvent"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/ProduceEvent.png" width="200"></a>

Creates and executes an event.

Further explanation on this Leaf can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Branch-Nodes#sparql-bt-load-behavior). TODO



## UI
Contains [Leaf Base UI](https://github.com/aantakli/AJAN-editor/wiki/Leaves#base-properties-ui) 

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/ProduceEvent_Properties.png" width="600" alt="Additional ProduceEvent UI">

 * *Event* - Dropdown to select which event should be loaded. The dropdown lists all previously created [Events](https://github.com/aantakli/AJAN-editor/wiki/Events)
 * *Construct Query* - Query to load the Behavior Tree with all necessary data. Can be edited by clicking <img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Agents/Icons/Edit%20Icon.png" width="25" height="25">. If you want to learn more about this Editor read more about it [here](https://github.com/aantakli/AJAN-editor/wiki/Leaves#editor)
    * *Origin Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase should be used for the following Query 
    * *Query* - This query contains the payload or content this event gets executed with. You can quick edit your RDF Query if you do not want to open the editor.

## Node Definition
```TTL
:EventProducer nd:class nd:Leaf;
	nd:name "Produce Event";
    nd:labelType nd:Dynamic;
    rdfs:label "DefaultEventProducer";
    nd:type bt:EventProducer;
    nd:style [
        a nd:StyleDef;
        nd:color "#85ade5";
        nd:shape nd:Roundrectangle;
        nd:padding "900%";
        nd:paddingTo "width";
         nd:icon "produce-event.png";
    ];
    nd:parameter [
        a nd:Parameter;
        nd:mapsTo ajan:event;
        nd:input nd:Event;
        nd:title "Event";
    ];
	nd:parameter [
        a nd:Parameter;
        nd:mapsTo bt:content;
        nd:title "Construct Query";
        nd:input nd:Query;
        bt:originBase "true";
        bt:targetBase "false";
        nd:type bt:ConstructQuery;
    ]
.
```