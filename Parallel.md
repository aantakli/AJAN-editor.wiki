## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/Parallel"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/Parallel.png" width="80"></a>

A parallel composite task handles "concurrent" behaviors. It's a special branch task that runs all children when stepped.
The Parallel Composite in Ajan acts on the __Sequence policy__. If you want to use the __Selector policy__ please visit [PrioParallel](https://github.com/aantakli/AJAN-editor/wiki/PrioParallel)

Further explanation on this Composite can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-parallel-standardbtnodes-plugin) and in the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#parallel)



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Composites#base-properties-ui) 

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/Parallel_Properties.png" width="600" alt="Additional Parallel UI">

 * *Join* - Toggle. If ticked the Composite will act as a __Join orchestrator__. If not ticked it will act as a __Resume orchestrator__. Please consult the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#parallel) for more information on orchestartors.

## Node Definition
```TTL
:Parallel nd:class nd:Composite;
    nd:name "Parallel";
    nd:labelType nd:Fixed;
    rdfs:label "\u21C9";
    nd:type bt:Parallel;
    nd:style [
        a nd:styleDef;
        nd:color "#FFFFFF";
        nd:shape nd:Hexagon;
        nd:padding "600%";
        nd:paddingTo "width";
    ] ;
	nd:parameter [
		a nd:Parameter;
		nd:mapsTo bt:join;
		nd:title "Join";
		nd:input xsd:boolean ;
		nd:default "true"^^xsd:boolean;
	] .
```