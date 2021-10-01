## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/PrioParallel"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/PrioParallel.png" width="80"></a>

A PrioParallel Composite task handles "concurrent" behaviors. It's a special branch task that runs all children when stepped.
The PrioParallel Composite in Ajan acts on the __Selector policy__. If you want to use the __Sequence policy__ please visit [Parallel](https://github.com/aantakli/AJAN-editor/wiki/Parallel)

Further explanation on this Composite can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-prioparallel-standardbtnodes-plugin) and in the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#parallel)



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Composites#base-properties-ui) 

![Additional PrioParallel UI](https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/PrioParallel_Properties.png "Additional PrioParallel UI")
 * *Join* - Toggle. If ticked the Composite will act as a __Join orchestrator__. If not ticked it will act as a __Resume orchestrator__. Please consult the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#parallel) for more information on orchestartors.