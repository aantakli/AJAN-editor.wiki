## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/Executor"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/Executor.png" width="80"></a>

Executes RDF based on a child node RDF knowledge.

Further explanation on this Composite can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Branch-Nodes#sparql-bt-executor)



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Composites#base-properties-ui) 

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/Executor_Properties.png" width="600" alt="Additional Executor UI">

 * *Sequence* - TODO André
 * *Select Child*
   * *Value* - Number Input. Selects the N<sup>th</sup> predecessor als the child for this Composite
   * *Select Query*
      * *Origin Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase should be used for the following Query 
      * *Query* - RDF Query which will be executed by this Composite an example can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Branch-Nodes#sparql-bt-executor)

## Node Definition
```TTL
:Executor nd:class nd:Composite;
    nd:name "Executor";
    nd:labelType nd:Fixed;
    rdfs:label "!";
    nd:type bt:Executor;
    nd:style [
        a nd:styleDef;
        nd:color "#FFFFFF";
        nd:shape nd:Hexagon;
        nd:padding "600%";
        nd:paddingTo "width";
    ] ;
	nd:parameter [
		a nd:Parameter;
		nd:mapsTo bt:sequence;
		nd:title "Sequence";
		nd:input xsd:boolean ;
		nd:default "true"^^xsd:boolean;
	] ;
    nd:parameterSet [
		a nd:ParameterSet;
		nd:mapsTo bt:selectChild ;
		nd:title "Select Child";
		nd:type bt:IntValue;
		nd:parameters ([
				a nd:Parameter;
				nd:mapsTo bt:intValue;
				nd:title "Value";
				nd:input xsd:int ;
				nd:default "1"^^xsd:int;
			][
				a nd:Parameter;
				nd:input nd:Query;
				nd:mapsTo bt:query;
				nd:title "Select Query";
				bt:originBase "true";
				bt:targetBase "false";
				nd:type bt:SelectQuery;
			]
		)
    ] .
```