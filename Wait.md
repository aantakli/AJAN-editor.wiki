## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/Wait"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/Wait.png" width="120"></a>

Halts the program for the given amount of milliseconds. Usually used as an interupt.

Further explanation on this Leaf can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/Standard-BT-Nodes#sparql-bt-wait-standardbtnodes-plugin).


## UI
Contains [Leaf Base UI](https://github.com/aantakli/AJAN-editor/wiki/Leaves#base-properties-ui) 

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/Wait_Properties.png" width="600" alt="Additional Wait UI">

 * *Milliseconds* - Time im Milliseconds the program should halt.

## Node Definition
```TTL
:Wait nd:class nd:Leaf;
	nd:name "Wait";
    nd:labelType nd:Dynamic;
    rdfs:label "DefaultWait";
    nd:type bt:Wait;
    nd:style [
        a nd:StyleDef;
        nd:color "#eea5ff";
        nd:shape nd:Roundrectangle;
        nd:padding "600%";
        nd:paddingTo "width";
        nd:icon "wait.png";
    ];
	nd:parameters ([
            a nd:Parameter;
            nd:mapsTo bt:milliseconds;
            nd:title "Milliseconds";
            nd:input xsd:int ;
            nd:default 0;
        ]
    )
.
```