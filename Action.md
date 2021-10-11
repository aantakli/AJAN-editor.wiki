## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/Action"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/Action.png" width="150"></a>

Executes an action with specific inputs.

Further explanation on this Leaf can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Leaf-Nodes#sparql-bt-action).



## UI
Contains [Leaf Base UI](https://github.com/aantakli/AJAN-editor/wiki/Leaves#base-properties-ui) 

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/Action_Properties.png" width="600" alt="Additional Action UI">

 * *Definition* - Dropdown which lets you select the action this Leaf should represent. The dropdown lists all previously created [actions](https://github.com/aantakli/AJAN-editor/wiki/Actions)
 * *Target Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase the result of this action should be saved in
 * *Evaluate IO* - TODO André
 * *Action Inputs* - List of all Inputs for this Action. New Inputs can be added by clicking on the __green *"+"*__ and existing ones can be deleted by clicking the __red *"-"*__. If you want to edit the Input click <img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Agents/Icons/Edit%20Icon.png" width="25" height="25">. If you want to learn more about this Editor read more about it [here](https://github.com/aantakli/AJAN-editor/wiki/Leaves#editor)
    * *Construct Query*
      * *Origin Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase should be used for the following Query 
      * *Query* - You can quick edit your RDF Query if you do not want to open the editor

## Node definition
```TTL
:Action nd:class nd:Leaf;
    nd:name "Action";
    nd:labelType nd:Dynamic;
    rdfs:label "DefaultAction";
    nd:type bt:Action;
    nd:style [
        a nd:StyleDef;
        nd:color "#FFFEE3";
        nd:shape nd:Polygon;
        nd:polygon "[-1, 0, -0.9, 1, 0.9, 1, 1, 0, 0.9, -1, -0.9, -1]";
        nd:padding "700%";
        nd:paddingTo "width";
        nd:icon "icons8-action.png";
    ];
    nd:list [
        a nd:List;
        nd:mapsTo bt:inputs;
        nd:title "Action Inputs";
        nd:parameter [
            a nd:Parameter;
            nd:input nd:Query;
            bt:originBase "true";
            bt:targetBase "false";
            nd:title "Construct Query";
            nd:type bt:ConstructQuery;
            nd:type bt:Input;
        ];
    ];
    nd:parameter [
        a nd:Parameter;
        nd:mapsTo bt:definition;
        nd:input nd:ACTNDef;
        nd:title "Definition";
    ];
	nd:parameter [
		a nd:Parameter;
		nd:mapsTo bt:targetBase;
		nd:title "Target Base";
		nd:input nd:Repo ;
	] ;
	nd:parameter [
        a nd:Parameter;
        nd:mapsTo bt:evaluate;
        nd:input xsd:boolean;
        nd:default "true"^^xsd:boolean;
        nd:title "Evaluate IO";
    ];
.
```