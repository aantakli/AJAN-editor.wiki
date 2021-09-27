## General
A selector is a branch task that runs each of its child behaviors in turn. It will return immediately with a success status code when one of its children runs successfully. As long as its children are failing, it will keep on trying. If it runs out of children completely, it will return a failure status code.

Further explanation on this Composite can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-prioparallel-standardbtnodes-plugin) and in the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#parallel)



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Composites#base-properties-ui) 

![Additional PrioParallel UI](https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/PrioParallel_Properties.png "Additional PrioParallel UI")
 * *Join* - Toggle. If ticked the Composite will act as a __Join orchestrator__. If not ticked it will act as a __Resume orchestrator__. Please consult the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#parallel) for more information on orchestartors.