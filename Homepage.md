The Homepage is the first page you will encounter if you start working with the AJAN-Editor. Here you can add, edit and remove the Repositories you want to manage threw the editor.

You have two options, either to create a new Repository or start working on an already existing one.

### Add a new Repository (Choose remote Triplestore)

[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Landingpage/Add%20Triplestore.png|alt=Add Triplestore]]
* The Triplestore Name can be any Name. It is used to easily identify your Triplestore
* The [[URI | Agents-Tab#URI]] is the Http-Endpoint to the RDF Storage where your Agent Data is stored. It could look similar to this:

`http://localhost:8090/rdf4j/repositories/`

* After you clicked the "add" button you will find the newly created Triplestore under *"Choose existing Triplestore"*
### Editing an existing Repository/Start working on it (Choose existing Triplestore)
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Landingpage/Added%20Triplestore.png|alt=Added Triplestore]]
* <img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Landingpage/Icons/Upload.png" width="25" height="25"> [TODO] Upload
* <img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Landingpage/Icons/Edit.png" width="25" height="25"> Edit the current Triplestore Name as well as the current [[URI | Agents-Tab#URI]]
* <img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Landingpage/Icons/Delete.png" width="25" height="25"> Remove the current triplestore from the list of known triplestore.

*Click anywhere on the entry to get into the AJAN-Editor interface for that triplestore*

### Load AJAN Packages

An AJAN package is a file that contains parts or whole AJAN agent models. These packages are used to exchange pre-modeled AJAN agents or behaviors etc. There are three methods for loading AJAN packages or predefined AJAN files: online and offline loading of packages via the AJAN Editor; or storing existing files in the AJAN service file system.

#### Method 1: Loading the files online

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Landingpage/LoadPackages/m1_#1.png" width="600">

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Landingpage/LoadPackages/m1_#234.png" width="600">

<img src="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Landingpage/LoadPackages/m1_#5.png" width="600">

First you go to the home screen of the AJAN Editor; you select #1 to download an AJAN package online (requires access to the WWW); load available packages with #2; select the X.ajan package in #3; confirm this selection with #4; and load the available files with #5.