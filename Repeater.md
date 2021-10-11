## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/Repeater"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Decorators/Repeater.png" width="80"></a>

The Repeater will repeat the wrapped task a certain number of times, possibly infinite. This task always succeeds when reaches the specified number of repetitions.

Further explanation on this Decorator can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Branch-Nodes#sparql-bt-repeater) and in the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator)



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Decorators#base-properties-ui)

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Decorators/Repeater_Properties.png" width="600" alt="Repeater Executor UI">

 * *Set Times*
   * *Value* - Number Input. Repeats the Task this many times.
   * *Select Query: ? intValue*
      * *Origin Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase should be used for the following Query 
      * *Query* - RDF Query which will be executed by this Decorator an example can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Branch-Nodes#example-in-turtlerdf-comments-strat-with--1)

## Node Definition
```TTL
:Repeater nd:class nd:Decorator;
    nd:name "Repeater";
    nd:labelType nd:Fixed;
    rdfs:label "\u27F3";
    nd:type bt:Repeater;
    nd:style [
        a nd:styleDef;
        nd:color "#ede8ff";
        nd:shape nd:Diamond;
        nd:padding "600%";
        nd:paddingTo "width";
    ] ;
	nd:parameterSet [
		a nd:ParameterSet;
		nd:mapsTo bt:setTimes ;
		nd:title "Set Times";
		nd:type bt:IntValue;
		nd:parameters ([
				a nd:Parameter;
				nd:mapsTo bt:intValue;
				nd:title "Value";
				nd:input xsd:int ;
				nd:default "1"^^xsd:int;
			][
				a nd:Parameter;
				nd:mapsTo bt:query;
				nd:type bt:SelectQuery;
				nd:title "Select Query: ?intValue";
				nd:input nd:Query;
				bt:originBase "true";
				bt:targetBase "false";
			]
		)
	] .
```