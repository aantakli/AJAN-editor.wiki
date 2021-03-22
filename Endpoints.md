## General
An endpoint is an HTTP/POST endpoint through which an initiated agent can receive RDF messages to forward them to a behavior for further processing via a generated event. To get a deeper technical understanding on what a endpoint is, have a look at the [AJAN-Service Documentation](https://github.com/aantakli/AJAN-service/wiki/2-AJAN-Agent-Template#agent-endpoint).

## UI
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Endpoints.png|alt=Endpoints]]
1. [[URI | Agents-Tab#URI]]
2. The name of the Endpoint _(can be any String)_
3. The capability provides additional Information which is carried through an URL parameter on Agent creation. *In this example the URL would look similar to this `http://localhost:8080/ajan/agents/TestAgentInstance?capability=test`*
4. After the endpoint run, this list of events gets fired