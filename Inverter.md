## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/Inverter"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Decorators/Inverter.png" width="80"></a>

Inverts the result of wrapped Task

Further explanation on this Decorator can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-invert-standardbtnodes-plugin) and in the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator)



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Decorators#base-properties-ui) 

## Node Definition
```TTL
:Inverter nd:class nd:Decorator;
    nd:name "Inverter";
    nd:labelType nd:Fixed;
    rdfs:label "\u2755";
    nd:type bt:Invert;
    nd:style [
        a nd:styleDef;
        nd:color "#ede8ff";
        nd:shape nd:Diamond;
        nd:padding "600%";
        nd:paddingTo "width";
    ] .
```