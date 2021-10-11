## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/UntilFail"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Decorators/UntilFail.png" width="80"></a>

The UntilFail Decorator will repeat the wrapped task until that task fails, which makes this decorator succeed.

Further explanation on this Decorator can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-until-fail-standardbtnodes-plugin) and in the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator)



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Decorators#base-properties-ui) 

## Node Definition
```TTL
:UntilFail nd:class nd:Decorator;
    nd:name "UntilFail";
    nd:labelType nd:Fixed;
    rdfs:label "\u27F3";
    nd:type bt:UntilFail;
    nd:style [
        a nd:styleDef;
        nd:color "#ede8ff";
        nd:labelColor "#C40000";
        nd:shape nd:Diamond;
        nd:padding "600%";
        nd:paddingTo "width";
    ] .
```