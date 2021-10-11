## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/UntilSuccess"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Decorators/UntilSuccess.png" width="80"></a>

The UntilSuccess Decorator will repeat the wrapped task until that task succeeds, which makes this decorator succeed.

Further explanation on this Decorator can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-until-success-standardbtnodes-plugin) and in the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator)



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Decorators#base-properties-ui) 

## Node Definition
```TTL
:UntilSuccess nd:class nd:Decorator;
    nd:name "UntilSuccess";
    nd:labelType nd:Fixed;
    rdfs:label "\u27F3";
    nd:type bt:UntilSuccess;
    nd:style [
        a nd:styleDef;
        nd:color "#ede8ff";
        nd:labelColor "#00BF00";
        nd:shape nd:Diamond;
        nd:padding "600%";
        nd:paddingTo "width";
    ] .
```