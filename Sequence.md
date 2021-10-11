## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/Sequence"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Composites/Sequence.png" width="80"></a>

A sequence Composite is a branch task that runs each of its child behaviors in turn. It will return immediately with a failure status code when one of its children fails. As long as its children are succeeding, it will keep going. If it runs out of children, it will return in success.

Further explanation on this Composite can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-sequence-standardbtnodes-plugin) and in the [GDXAI Documentation](https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#sequence)



## UI
Contains [Composite Base UI](https://github.com/aantakli/AJAN-editor/wiki/Composites#base-properties-ui) 

## Node Definition
```TTL
:Sequence nd:class nd:Composite;
    nd:name "Sequence";
    nd:labelType nd:Fixed;
    rdfs:label "\u2B62";
    nd:type bt:Sequence;
    nd:style [
        a nd:styleDef;
        nd:color "#FFFFFF";
        nd:shape nd:Hexagon;
        nd:padding "600%";
        nd:paddingTo "width";
    ] .
```