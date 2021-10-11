## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/LoadBehavior"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/LoadBehavior.png" width="200"></a>

Loads, initializes and executes a Behavior Tree by an URI.

Further explanation on this Leaf can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Branch-Nodes#sparql-bt-load-behavior).



## UI
Contains [Leaf Base UI](https://github.com/aantakli/AJAN-editor/wiki/Leaves#base-properties-ui) 

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/LoadBehavior_Properties.png" width="600" alt="Additional LoadBehavior UI">

 * *Reset Behavior* - If not set the Behavior Tree will be cached and loaded from there if this Leaf gets executed again. If set the Behavior Tree will be loaded completely from scratch.
 * *Select Query: ?behaviorURI* - Query to load the Behavior Tree with all necessary data. Can be edited by clicking <img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Agents/Icons/Edit%20Icon.png" width="25" height="25">. If you want to learn more about this Editor read more about it [here](https://github.com/aantakli/AJAN-editor/wiki/Leaves#editor)
     * *Target Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase the result of this Event should be saved in
    * *Query* - You can quick edit your RDF Query if you do not want to open the editor

## Node Definition
```TTL
:LoadBehavior nd:class nd:Leaf;
	nd:name "Load Behavior";
    nd:labelType nd:Dynamic;
    rdfs:label "DefaultLoadBehavior";
    nd:type bt:LoadBehavior;
    nd:style [
        a nd:StyleDef;
        nd:color "#f46255";
        nd:shape nd:Rectangle;
        nd:padding "900%";
        nd:paddingTo "width";
        nd:icon "icons8-tree-loadbt.png";
    ];
    nd:parameter [
        a nd:Parameter;
        nd:mapsTo bt:resetBehavior;
        nd:input xsd:boolean;
        nd:default "true"^^xsd:boolean;
        nd:title "Reset Behavior";
    ];
	nd:parameter [
        a nd:Parameter;
        nd:mapsTo bt:behaviorUri;
        nd:title "Select Query: ?behaviorURI";
        nd:input nd:Query;
        bt:originBase "true";
        bt:targetBase "false";
        nd:type bt:BehaviorUri;
        nd:type bt:SelectQuery;
    ]
.
```