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
## Usage Example
<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/Executor%20Usage%20Example.png" width="600">

```SPARQL
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX example: <http://www.example.com/car#>

SELECT ?intValue
WHERE {
    ?task rdf:type example:Roadsignal .
    ?task example:operation ?operation .
		BIND (IF ( CONTAINS(?operation,"Right Turn"), 1,
            IF ( CONTAINS(?operation,"Obstacle Left"), 1,
			IF ( CONTAINS(?operation,"Intersection Right"), 1,
			IF ( CONTAINS(?operation,"Left Turn"), 2,
			IF ( CONTAINS(?operation,"Obstacle Right"), 2,
			IF ( CONTAINS(?operation,"Intersection Left"), 2,
			IF ( CONTAINS(?operation,"Clear Road"), 3,
			IF ( CONTAINS(?operation,"Intersection Straight"), 3,
			IF ( CONTAINS(?operation,"Green Light"), 3,
			IF ( CONTAINS(?operation,"Red Light"), 4,
			IF ( CONTAINS(?operation,"Pedestrain"), 4,
			IF ( CONTAINS(?operation,"Stop Sign"), 4,
		0)))))))))))) as ?intValue) {
		SELECT ?task
		WHERE {
			?running example:runningTask ?task .
		}
	}
}
```

This is an exemplary usage of an executor node for a car to decide, wether it should turn either left or right, drive straight or brake. It does this mapping different roadsignals to the respective index of the childnodes of the executor which represent the required task via an actionNode. For example, if the car sees a stop sign, it maps this to 4, the index of the actionNode "Brake".

#### Knowledgegraph for this example
<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/executor_node_knowledgegraph_.png" width="600">

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix example: <http://www.example.com/car#> .

example:task1 rdf:type example:Roadsignal ;
              example:operation "Right Turn" .

example:task2 rdf:type example:Roadsignal ;
              example:operation "Left Turn" .

example:task3 rdf:type example:Roadsignal ;
              example:operation "Clear Road" .

example:task4 rdf:type example:Roadsignal ;
              example:operation "Red Light" .

example:task5 rdf:type example:Roadsignal ;
              example:operation "Obstacle Left" .

example:task6 rdf:type example:Roadsignal ;
              example:operation "Pedestrian" .

example:car1 example:runningTask example:task1 .
example:car1 example:runningTask example:task3 .
example:car2 example:runningTask example:task4 .
example:car2 example:runningTask example:task5 .
```