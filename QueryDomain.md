## General
<a href="https://github.com/aantakli/AJAN-editor/wiki/QueryDomain"><img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/QueryDomain.png" width="200"></a>

Queries an HTTP GET endpoint, which should return a valid RDF response.

Further explanation on this Leaf can be found in the [Ajan-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Branch-Nodes#sparql-bt-load-behavior). TODO



## UI
Contains [Leaf Base UI](https://github.com/aantakli/AJAN-editor/wiki/Leaves#base-properties-ui) 

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Leaves/QueryDomain_Properties.png" width="600" alt="Additional QueryDomain UI">

 * *Target Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase the result of this action should be saved in
 * *Select Query: ?requestURI* - Query to load the Behavior Tree with all necessary data. Can be edited by clicking <img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Agents/Icons/Edit%20Icon.png" width="25" height="25">. If you want to learn more about this Editor read more about it [here](https://github.com/aantakli/AJAN-editor/wiki/Leaves#editor)
    * *Origin Base* - Dropdown Select __Agent-, Execution-, Behavior-, Domain- or Service Knowledge__ for which Knowledgebase should be used for the following Query 
    * *Query* - Query to fetch the HTTP GET endpoint. You can quick edit your RDF Query if you do not want to open the editor.

## Node Definition
```TTL
:QueryDomain nd:class nd:Leaf;
	nd:name "Query Domain";
    nd:labelType nd:Dynamic;
    rdfs:label "DefaultQueryDomain";
    nd:type bt:QueryDomain;
    nd:style [
        a nd:StyleDef;
        nd:color "#63ffb3";
        nd:shape nd:Polygon;
        nd:polygon "[-1, 0, -0.9, 1, 0.9, 1, 1, 0, 0.9, -1, -0.9, -1]";
        nd:padding "700%";
        nd:paddingTo "width";
        nd:icon "icons8-new-post.png";
    ];
	nd:parameters ( [
            a nd:Parameter;
            nd:mapsTo bt:targetBase;
            nd:title "Target Base";
            nd:input nd:Repo ;
        ][
	        a nd:Parameter;
	        nd:mapsTo bt:queryUri;
	        nd:title "Select Query: ?requestURI";
	        nd:input nd:Query;
	        bt:originBase "true";
	        bt:targetBase "false";
	        nd:type bt:SelectQuery;
	        nd:type bt:QueryUri;
    ] )
.
```