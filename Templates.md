## Overview
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Definitions/Template/Overview.png|alt=Overview]]
1. [Editor](#editor) Here you can edit the Query for this template
2. [Parameter](#parameter) Here general parameters of the template, like its name and description get defined.
3. [Exposed Parameters](#exposed-parameters) Here you can edit which kind of input the user of the template will have, for the placeholders defined in the query.
4. [Preview](#preview) A preview of how the user will view this template.


## Editor
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Definitions/Template/Query.png|alt=Editor]]
1. Load a previously saved Query
2. Free text field where you can define the respective SPARQL Query

## Parameter
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Definitions/Template/Template%20Parameters.png|alt=Parameter]]
1. Name of the Parameter
2. Description of the Template
3. Dropdown selection for the kind of node. You can choose between "Action", "Condition", "Update" and All
4. [[URI | Agents-Tab#URI]] of the Target Base

## Exposed Parameters
There are 4 different kinds of inputs you can choose from. "Input", "Dropdown", "SPARQL-Dropdown" and "Radio Buttons".
### Default Input:
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Definitions/Template/Exposed%20Parameters/Input.png|alt=Exposed Parameters]]
1. Name of the Parameter
2. Placeholder shown in the Input-Field
3. Selection of the type of Input. You have the choice between "Input", "Dropdown", "SPARQL-Dropdown" and "Radio Buttons"
4. Free text field for the Tooltip for this Parameter

These 4 attributes stay the same for all 4 kinds of inputs. But there are additional attributes for the "Dropdown"/"Radio Buttons" input type and the "SPARQL-Dropdown".
### Dropdown/Radio Buttons
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Definitions/Template/Exposed%20Parameters/Dropdown.png|alt=Dropdown/Radio]]
1. A list of all available inputs. Additional inputs can be added via the plus symbol
2. The Entry which will be shown to the user
3. The actual value which will be used in the query
### SPARQL-Dropdown
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Definitions/Template/Exposed%20Parameters/SPARQL-Dropdown.png|alt=SPARQLDropdown]]
1. [[URI | Agents-Tab#URI]] for a knowledgebase for this template
2. The SPARQL select query for this knowledgbase. Threw this query will be determined which inputs will be displayed to the user. 


## Preview
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/PSD/Exported/Definitions/Template/Template%20preview.png|alt=Preview]]
Gives a preview of how the UI will look like for the exposed Parameters
1. Title of this Template
2. Description of this Template
3. Name of Parameter 1
4. Input-Field for Parameter 1
5. Description of Parameter 1