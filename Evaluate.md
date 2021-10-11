## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/Evaluate"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/Evaluate.png" width="200"></a>

Simulates all following nodes and saves the results.

Further explanation on this Leaf can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Leaf-Nodes#sparql-bt-evaluate).



## UI
Contains [Leaf Base UI](https://github.com/aantakli/AJAN-editor/wiki/Leaves#base-properties-ui) 

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/Evaluate_Properties.png" width="600" alt="Additional Evaluate UI">

 * *Target Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase the result of this action should be saved in
 * *Query* - List of all Queries for this simulation. New Queries can be added by clicking on the __green *"+"*__ and existing ones can be deleted by clicking the __red *"-"*__. If you want to edit the Query click <img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Agents/Icons/Edit%20Icon.png" width="25" height="25">. If you want to learn more about this Editor read more about it [here](https://github.com/aantakli/AJAN-editor/wiki/Leaves#editor)
    * *Construct Query*
      * *Origin Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase should be used for the following Query 
      * *Query* - You can quick edit your RDF Query if you do not want to open the editor

## Node Definition

```TTL
:Evaluate nd:class nd:Leaf;
    nd:name "Evaluate";
    nd:labelType nd:Dynamic;
    rdfs:label "DefaultEvaluate";
    nd:type bt:Evaluate;
    nd:style [
        a nd:StyleDef;
        nd:color "#cea6ff";
        nd:shape nd:Roundrectangle;
        nd:padding "600%";
        nd:paddingTo "width";
        nd:icon "evaluate.png";
    ];
	nd:parameter [
		a nd:Parameter;
		nd:mapsTo bt:targetBase;
		nd:title "Target Base";
		nd:input nd:Repo ;
	];
    nd:list [
        a nd:List;
        nd:mapsTo bt:initialKnowledge;
        nd:title "Query";
        nd:parameter [
            a nd:Parameter;
            nd:input nd:Query;
            bt:originBase "true";
            bt:targetBase "false";
            nd:title "Construct Query";
            nd:type bt:ConstructQuery;
        ];
    ];
.
```