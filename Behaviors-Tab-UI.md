## Overview
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Overview.png|alt=Overview]]
1. The header is used for general purpose Tasks. [See more](#header)
2. Graph manipulation is used to add features to a given graph. [See more](#graph-manipulation)
3. Here you can modify and view any given graph. [See more](#graph)
4. Here you can modify and view the properties of a node either in casual or advanced view. [See more](#properties)
## Header
[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Buttons.png|alt=Header]]
1. Hovering over the file button, a Dropdown will open. You can choose between either exporting or importing single behavior trees (BT) or the entire repository. ! Note that importing a BT with the same name as a currently existing one will overwrite the current BT. The same goes for importing an entire repository which will effect the whole repository. The Editor will warn you about which BTs will be overwritten.
2. On Hover Create will pop up a drop open a <a href="https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/behavior_create.png?raw=true" target="_blank">dropdown</a> with 3 Options
   1. Create BT - On click it will open up a <a href="https://raw.githubusercontent.com/aantakli/AJAN-editor/feature/wiki/assets/Behaviors/Add%20Modal.png" target="_blank">modal</a> with one input field, which requires you to enter a name for a new graph, which will be created afterwards.
   2. Clone BT - Will clone your currently opened behavior tree. The newly created behavior tree will have the same name as the currently opened one, with the suffix "_clone"
   3. Generate Agent - Will generate an Agent with default configuration form your current behavior tree
3. On Hover Create will pop up a drop open a <a href="https://raw.githubusercontent.com/aantakli/AJAN-editor/feature/wiki/assets/Behaviors/behavior_delete.png" target="_blank">dropdown</a> with 2 Options
   1. Delete BT - Deletes the currently selected BT
   2. Remove Selection - Will remove the currently selected elements. [See more](#graph)
4. Save you current modifications to the selected graph
5. Sort will rearrange the currently selected graph. See <a href="https://raw.githubusercontent.com/aantakli/AJAN-editor/feature/wiki/assets/Behaviors/Gifs%20Unedited/sorting.gif" target="_blank">here</a> for a better understanding. 
## Graph Manipulation
In this sidebar you can select the graph you want to work on. You can also drag and drop new components into the currently selected graph, more on that [here](#graph).
Each of the headings is clickable in collapses into a dropdown to reveal or hide its components.

[[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Collapsed%20Gaph%20Manipulation.png|alt=Graph Manipulation Labeled]]

1. Here you can select the graph you want to work on. All graphs already created will appear here. After you created a new graph and reloaded the page, the newly added graph will appear here as well.
2. Here all [Composites](https://github.com/aantakli/AJAN-editor/wiki/Composites) will be listed. They can be draged and dropped into you current graph. More on that [here](#graph)
3. Here all [Decorators](https://github.com/aantakli/AJAN-editor/wiki/Decorators) will be listed. They can be draged and dropped into you current graph. More on that [here](#graph)
4. Here all [Leaves](https://github.com/aantakli/AJAN-editor/wiki/Leaves) will be listed. They can be draged and dropped into you current graph. More on that [here](#graph)
5. Here all Graphs you will be listed again to select them as nodes in the currently selected graph. They can be draged and dropped into you current graph. More on that [here](#graph)
## Graph
Any graph can be modified and interacted with in multiple ways. All of which will be explained with the help of GIFs simply open one of the following dropdowns to get a preview of how it will look like in the Editor.
<details>
  <summary>Panning</summary>
  [[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Gifs%20Unedited/panning.gif|alt=Panning]]
</details>


To move your graph around in the editor without moving any parts of it, click on any available whitespace next to your graph, hold the left mouse button activated and move your mouse around. The graph will follow your mouses movements.
<details>
  <summary>Zooming</summary>
  [[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Gifs%20Unedited/zooming.gif|alt=Zooming]]
</details>


To zoom in and out of your graph, use your mouses srollwheel. Scrolling upwards will zoom into the graph, scrolling downwards will zoom out of the graph. Whilst zooming in, it will take you cursors position as the center of scrolling. This can make navigating a large graph easier than panning around the graph. Just zoom a bit out, hover your cursor above the part you will focus on next and zoom in again.
<details>
  <summary>Selecting</summary>
  [[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Gifs%20Unedited/selecting.gif|alt=Selecting]]
</details>


To select a single item in the graph editor just left click it. You can select any element in the editor, including edges between different nodes. Depending on what you have selected the [properties sidepanel](#properties) will change.
To select multiple elements at once, you can hold down <kbd>Ctrl</kbd> and click on the elements you want to select. You can also deselect an already selected element, when trying to select multiple elements, by clicking it again.
You can also select multiple elements in an area, if you hold <kbd>Ctrl</kbd> and the left mouse button at once and drag over the desired area. 
To deselect everyting just click on any available whitespace next to the graph
<details>
  <summary>Adding, deleting and rearranging</summary>
  [[https://github.com/aantakli/AJAN-editor/blob/feature/wiki/assets/Behaviors/Gifs%20Unedited/adding+deleting.gif|alt=Adding, Deleting, rearranging]]
</details>


To add a new node to the graph, search the desired element in the [graph manipulation](#graph-manipulation) sidebar, click and hold the left mouse button and drag it into the graph editor area, then release the left mouse button.

To add a new edge between to nodes hover over the starting node. You will notice a purple circle appearing on the node, hover it and click and hold your left mouse button and move it over the node you want to connect to, than release the left mouse button.

To delete an element just select it and press <kbd>del</kbd>. You can also delete multiple elements at once, if you select all of them and hit <kbd>del</kbd>. Alternatively the "Remove Selection" Button can be used, as described [here](#header).

To rearrange an element just click it and hold the left mouse button and move your cursor to the desired place and release the left mouse button. You can also rearrange multiple elements at once, just select the desired elements, click and hold one of them and drag them to the desired place.

### Notes
None connected Nodes will not be saved if you hit save, this is due to the logic as to how the graph is stored internally.

## Properties
Here you can edit the properties of the respective [Composite](https://github.com/aantakli/AJAN-editor/wiki/Composites), [Decorator](https://github.com/aantakli/AJAN-editor/wiki/Decorators) or [leaf](https://github.com/aantakli/AJAN-editor/wiki/Leaves). They differ from one component to another, for more information on the specific properties of a component please refer to the specific page of the component.

<img src="https://raw.githubusercontent.com/aantakli/AJAN-editor/feature/wiki/assets/Behaviors/required_action_properties.png"  width="30%" height="30%">

If the component requires you to define anything, such as queries or events, the input will be validated by the editor. In case of a query, it will also check for of syntactic correctness. If any error is found the respective input field will be outlined red. In case of a query there will also appear a red dot within the query editor input field. If that dot is hovered, a message with what is wrong with the query will appear. 

<img src="https://raw.githubusercontent.com/aantakli/AJAN-editor/feature/wiki/assets/Behaviors/required_action_node.png"  width="30%" height="30%">

The node within the editor, will also display a red dot in such a case.