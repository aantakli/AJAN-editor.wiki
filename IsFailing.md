## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/IsFailing"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Decorators/IsFailing.png" width="80"></a>

Is true is wrapped Task is currently failing and false if otherwise.

Further explanation on this Decorator can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-isfailing-standardbtnodes-plugin).



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Decorators#base-properties-ui) 

## Node Definition
```TTL
:IsFailing nd:class nd:Decorator;
    nd:name "IsFailing";
    nd:labelType nd:Fixed;
    rdfs:label "X";
    nd:type bt:IsFailing;
    nd:style [
        a nd:styleDef;
        nd:color "#ede8ff";
        nd:labelColor "#C40000";
        nd:shape nd:Diamond;
        nd:padding "600%";
        nd:paddingTo "width";
    ] .
```