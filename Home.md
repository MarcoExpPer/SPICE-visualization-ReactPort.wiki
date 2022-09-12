# Documentation
This is a brief description of how the visualization tool works.

## Index
1. [Overview](#Overview)
1. [App index](#App-index)
1. [User Options](#User-Options)
1. [All perspectives manager](#All-perspectives-manager)
   1. [Node dimensions strategy](#Node-dimensions-strategy)
1. [Perspective view](#Perspective-view)
   1. [Events Controller](#Events-Controller) 

## Overview
This project is divided in 4 different code blocks represented in the following figure, each one with different functionality:

* The **app index** (red) or main manager. Index of the app that builds all the components of the project, sends and validates the required GET requests and connects the user’s view options with the all-perspectives-manager.
* The **user options** (yellow). Several dropdowns and buttons that allow the user to change how the visualization is viewed and what perspectives is the user going to observe.
* The **all-perspectives-manager** (blue). Creates each perspective view component and broadcasts the necessary data between perspectives, for example, when a node is clicked, this component will broadcast the id of the clicked node so all perspectives can show the node’s data in their dataTables.
* The **perspective view** (green). Creates the vis.js network with the necessary options, updates the legend configuration, reacts to all vis.js events like on-click events and creates 2 tables to show the data of the currently clicked node and community.

The arrows indicate roughly what object is the parent of each object.

![Project outline](https://github.com/MarcoExpPer/SPICE-visualization-ReactPort/blob/main/vis%20diagram.png)


## App index

The app index creates: a toolbar componente that will hold all user options, the all perspectives manager and auxiliary objects to send and validate GET requests.	

All user options are stored in three different states, an object called viewOptions with the options that will be used by each perspective view, the layout that will be used by the all perspectives manager and the fileSource.

During the start up of the application or when the user selects a new FileSource, the request manager will send a GET request to the selected source, the promise will be validated and updated in the allPerspectives state. The user options will react accordingly disabling the legend and updating the available perspectives while the all perspectives manager will clear all active perspectives and reset itself to default.

All active perspectives are sorted in pairs inside the viewData manager. Whenever the user selects a specific perspective, it will be requested and validated before adding it to the viewData manager.


## User Options

The user options are composed of several different and independent dropdowns.

The **FIle Source** dropdown allows the user to change the source of all perspectives. Current supported options are local files and this project github repository. The APL is still work in progress.

The **Layout** dropdown allows the user to change how different perspectives are shown when they are paired. When two views are active, the layout will change to allow easier comparisons between both views. This choice chooses between paring them horizontally, shrinking their width, or vertically, shrinking the height.

The **Options** dropdown has different options to customize how the info of each vis.js network is shown:

* **Hide node labels** (active by default). Hides the id and label parameters of every node in the vis network and in the data tables.
* **Hide unselected edges**. Hides all edges that are not directly connected to the selected node. Hide all edges if there is no node selected.
* **Minimum similarity slider** (0.5 by default). Hides all edges with less than the value. Has priority above the previous option.
* **Remove % of edges slider**. Deletes a random percentage of all edges of the network. Edges deleted won't be shown or highlighted in any way. Greatly improves performance for edge heavy networks.
* **Make edge width variable**. Changes the width of every edge to scale with its value.
* **Activate node border**. Activate a third dimension for all nodes, the border’s color,  if the networks have a third explicit community value.

**Select perspectives** dropdown is disabled unless an available file source is selected. Allows the user to activate or disable each available perspective. Blue means the perspective is already active, purple means its loading and white means is disabled.

**Legend** dropdown is disabled if all perspectives are disabled. It allows the user to see what each node’s dimension means. The user can also click each legend option to conceal all nodes that contain that value.


## All perspectives manager

The All perspective manager creates all perspective views, broadcasts any necessary data to all perspectives and controls what perspective has the focus of the user to track where to show the tooltip. (there is only one tooltip for all perspectives).

This object receives all active perspectives already sorted in pairs. Depending on if a perspective is in a pair or is single, it will use the layout option to adapt the perspective view.

The viewOptions object is shared between all perspective views, so whenever an option changes, all those components can react to the change. Additionally, when a node in a network is clicked, the id of the selected node will change for all active perspectives, allowing each perspective to show the data they have about that node.

Whenever the user clicks inside a network, that network will get the focus and will be able to show the tooltip with the data if the tooltip is enabled. Each perspective view has the responsibility of enabling the tooltip.

### Node dimensions strategy

All perspectives must follow the same legend configuration, so when the first perspective is activated, it creates a dimension strategy object that will be shared between all perspective views and will be used by the legend to create its configuration.

The dimension strategy object has the responsibility of changing all node visual dimensions to match the relation explicit-community-value -> dimension. For example, all nodes whose language explicit community value is “ENG” will be blue, if its “SPA” it will be red, etc.

Currently there are 3 different dimensions. The first two are always activated if there are enough explicit communities, the third dimension must be manually activated in the options dropdown because it disrupts the visualization.

**Node’s background color**. As the name suggests, it changes the background color of the node. When a node is concealed, it will change to a semi-transparent gray color.

**Node’s shape**. Changes the shape of the node. Some of the available shapes are dots, squares, triangles and hexagons. Does Not interact with node concealment.

**Node’s border color**. As the name suggests, it changes the border color of the node and increases its width. When a node is concealed, it will change to a semi-transparent gray color darker than the background gray.



## Perspective view

The perspective view creates a vis.js network, creates all its configuration, and reacts to vis.js events and viewOptions object changes. 
To make the organization easier, there are different objects with different responsibilities that interact with each component of vis.js networks.

The **perspective view component** is the proper react component that will create the network and will connect the reactions to viewOptions changes and other states with each object.

**Node visuals** is an object in charge of interacting with the node dimensions strategy object to change how nodes are viewed and if they should be concealed. If the option is yet to be created, it parses all nodes to obtain all explicit communities and its values and creates a new node dimensions strategy. Additionally, it changes the location of all nodes of the network to match a circular pattern for easier visualization.

**Edge visuals** is an equivalent object but for edges. Controls how edges are seen and when they should be concealed, hidden or removed.

**Bounding Boxes** iterates over all nodes to obtain the list of each implicit community, the nodes inside such a community and calculates a bounding box that surrounds all of them. With this information is capable of drawing the bounding boxes and knowing if a coordinate of the network is inside a bounding box.

### Events Controller
The events controller is an object more complex that interacts with all the above objects depending on the vis.js’s event fired.
	
* **Before Drawing** event. Fired right before vis.js draws all nodes and edges. This event tells the bounding boxes object to draw the bounding boxes of all nodes so they are drawn below/behind the nodes.
* **Zoom** event. Fired when the user zooms with the mouse scroll wheel or similar inputs. If this network is focused, it enables and updates the tooltip position to match the zoom level and make sure the tooltip focus is inside the canvas.
* **Dragging** event. FIred when the user drags the network, holding a click on an empty space and moving the mouse. Does the same as the zoom event.
* **Animation finished** event. Fired when any animation of the network finishes. In this case, a code driven zoom is considered an animation. Does the same as the zoom event.
* Resize event. Fired when the container of the network is resized. Happens whenever the layout of the network changes from a single network to a paired network. Zooms to fit all nodes inside the new canvas size.

There is another more complex event related to the **user click** that interacts with the all perspectives object and the node and edge visuals objects. When a click inside the canvas happens, there are 3 possible situations:

When a **node is clicked**. This network is set as the focused network, all networks data tables are updated with this node information and community data, a tooltip pops out nearby the node in the focused network showing the node’s data. All networks zoom to fit in the canvas all nodes directly connected with the clicked node and all other nodes are concealed. All edges directly connected are highlighted.

When a **bounding box is clicked**. This network is set as the focused network, all networks data tables are cleared, except the network clicked that shows the information of the community data related to the bounding box. A tooltip pops nearby the bounding box with the community’s data. This network zooms to fit all nodes inside the bounding box while unselecting any node or edge previously selected.

When **nothing is clicked**. All networks zooms out to fit all nodes of each network while unselecting any node or edge previously selected and clearing all dataTables.
