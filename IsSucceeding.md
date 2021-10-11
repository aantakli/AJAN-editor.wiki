## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/IsSucceeding"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Decorators/IsSucceeding.png" width="80"></a>

Is true is wrapped Task is currently succeeding and false if otherwise.

Further explanation on this Decorator can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-issucceeding-standardbtnodes-plugin).



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Decorators#base-properties-ui) 

## Node Definition
```TTL
:IsSucceeding nd:class nd:Decorator;
    nd:name "IsSucceeding";
    nd:labelType nd:Fixed;
    rdfs:label "\u2713";
    nd:type bt:IsSucceeding;
    nd:style [
        a nd:styleDef;
        nd:color "#ede8ff";
        nd:labelColor "#00BF00";
        nd:shape nd:Diamond;
        nd:padding "600%";
        nd:paddingTo "width";
    ] .
```