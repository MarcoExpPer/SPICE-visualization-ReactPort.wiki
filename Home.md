# Documentation
This is a description of how the application code works.

## Index
1. [Overview](#Overview)
2. [App index](#App-Index)
    1. [Structure of App UI](#Structure-of-App-UI)
3. [Visualization Tool](#Visualization-Tool)
    1. [Visualization of Perspectives](#Visualization-of-perspectives)
    2. [DataColumn](#DataColumn)
    3. [Control of each perspective](#Control-of-each-perspective)
4. [Perspective Builder](#Perspective-Builder)
    1. [Structure of the Perspective Builder UI](#Structure-of-ConfigurationTool-UI)
    2. [Structure of a seedFile](#Structure-of-a-seedFile)
5. [Save Perspectives](#Save-Perspectives)
    1. [Structure of the Save Perspectives UI](#Structure-of-SavePerspectives-UI)


## Overview
The project is divided in 4 features/components:

* **App.tsx** is a component that links all the other features, holds the higher level state of the application and share different global variables between them, like the requestManager to connect VISIR with the Community Model.

* **Visualization tool** is the main feature of the application. Loads perspectives for visualization purpouses and the user can interact with the nodes and communities of the network.

* **Perspective Builder** is another feature to create personalized perspectives picking what similarity/dissimilarity to pick, what artworks attributes to compare and more advanced options.

* **Save Perspectives** is a feature that allows the user to download perspectives from the CM to upload later to a CM. 

## App Index

The app index creates the base UI components to be able to use all the other features of the application. Additionally, it creates and maintains other different states/objects that will be used everywhere in VISIR.

**App.tsx:** has the navigation bar component that holds the main options and features of the application. It also has the states/objects as already told.

**RequestManager.ts:** is a class that centralizes all the communication with the Community Model. From requesting a list with all available perspectives to sending perspective configuration files.

**CTranslation.ts:** is a class that centralizes the translation and localization of the application.

**LoadingFrontPanel.tsx:** is a basic component, but it's important for all the application. This component disables the interactions of the user with VISIR while something is loading in the background. For example, when a new perspective is being requested to the Community model.

### Structure of App UI

The structure of the App UI is mostly a navigation bar with different buttons and dropdowns to activate/deactivate different options.
From left to right the buttons are:

1. VISIR button, clicking it will refresh the webpage.
2. (_AllVisirOptions.tsx_). AllVisirOptions button, the cog button. This dropdown allows the user to pick the source of the visualization files and configurate some visualization options. 
3. Save Perspectives button, the floppy disk button. This button opens the [Save Perspectives](#Save-Perspectives) feature.
4. Perspective Builder button, the screwdriver-wrench button. Clicking it will open the [Perspective Builder](#Perspective-Builder) feature.
5. (_SelectPerspectiveDropdown.tsx_). Select Perspective Button (A and B). Allows the user to pick up to two different perspectives to visualize.
6. Collapse Button (left and right). They only appear if two perspectives are active. They will collapse the visualization to one of the sides to increase the view space of one of the networks without losing the secondary network.
7. Update Button, the rotating arrows button. Clicking it will clear the active perspectives and will ask the CM for an update on the available perspectives.
8. (_LegendComponent.tsx_). Legend Button. This dropdown toggles the Legend information. Here the user can see the relationship between the users colors and shapes with their explicit community values. Addittionaly, the user can click the legend rows to hide all the users with such attributes.
9. When the width of the screen is not enought to fit all options, a hamburger button will appear with some of these options removed from the navigation bar, to save space.

## Visualization Tool

The visualization tool is the main feature of the application and is divided across different, complex and simple components. It can be divided in three main parts.

**Visualization of perspectives** is the portion in charge of showing vis.js network, interactions with the user clicks between all active perspectives and to share some states between all active perspectives. Like what the user has clicked or if any of the perspectives should be collapsed.

**DataColumn** is a column at the side of an active perspective (that is not collapsed). In this column, the user can see different information based on what the user has clicked. If the user clicks a node, the dataColumn will show the Node's information including its community. If a Community is clicked, only the community's information will be shown.

**Control of each perspective** is the backend of the visualization. It tells the **Visualization of perspectives** what's the color of each node in the network, reacts to the user events, draw the bounding boxes of the communities, separate the nodes in their communities in a specific layout and more things.

### Visualization of perspectives
This component on itself can be divided into two components:

**PerspectivesGroup.tsx** is in charge of the shared states between the networks like what is the current selected object, what network is the user clicking. The tooltip is created here depending on the location of the current selected object. If two perspectives are active, this component also collapses the perspectives based on the Collapse Buttons clicks. When all perspectives are unloaded, it restart's everything to default.

**PerspectiveView.tsx** is the component that actually adds the vis.js network to the visualization. Creates the DataColumn and the network controller while also communicating user events to that controller. There are two examples of these events, when the user changes any visualization option (like show labels), this component will detect that change and will tell the network controller to update all nodes to show their labels. The other event is when a shared state between perspectives is modified, for example when the user clicks on a node, perspectivesGroup.tsx will update the new selected object, and PerspectiveView.tsx will try to recognize if the node clicked is from this network, is a medoid or its from the other network. In any case, it will tell the network controller what to do.
 
### DataColumn

The data column is created by different, simpler components to show different information to the user. Each dataColumn is related to a perspective data, so the information shown in each of them may be differ even when the same user exists in both perspectives. 

Additionally, when showing explanations about implicit attributes of a community, the user can interact with a treeMap or a button to filter the visualization based on that attribute. In the case of a treeMap, all communities that have the same explanation and have the clicked attribute as its greater value will be highlighted. In the case of a list with buttons, any community that has the same explanation with the clicked attribute will be highlighted.

**DataColumn.tsx** shows the information about a community and creates the nodePanel of the selected user. The community information is divided in two areas:
*  **Basic information** at the start of the community Description, lists the name of the community, the number of citizens and the artworks most relevant to this community. Artworks are represented as panels with the name of the author, the tittle of the artwork, and image of the artwork and the number of users of this community that has interacted with it. These panels are slotted into an accordion.
*  **Community's explanations** after the Basic information, the different community explanations will be shown. Each type of explanation will change how they are visually represented. 
    * Explicit attribute bars. Two bars will show the % of each explicit attribute (legend attributes) of all users of the community.
    * Implicit attribute map. The implicit attributes of the community will be shown as a word cloud and as a treeMap. Clicking on any of the values of the treeMap will filter the visualization to match all communities with such value as the greatest value of its map.
    * Implicit attribute list. Similar to the previous explanation, the implicit attributes of the community will be shown as a list of attributes with a red button at the left of each row. Clicking the button will filter all communities to highlight any community that contains this explanation and the clicked value.
    * Medoid explanation. Each community has a representative user, this explanation shows the nodePanel of such user.

**nodePanel.tsx** creates a panel with the information and data from the user, excluding any description of the community, because that's the DataColumn.tsx responsibility. This panel will list the user's explicit attributes (legend attributes), its implicit attributes (if they exist) and will list all the user's contributions in two accordions. First the interactions related to its community, and then all the other interactions. 

Each interaction is represented in a similar way as artworks relevant to a community. It will show the same data about the artwork related to the interaction, but it will include some text originated from the user, and a wordCloud/treeMap of the emotions felt by the user.

### Control of each perspective

Each perspective has its own set of controllers that parses the perspective's data, configurates the visualization options of the vis.js network and reacts to the different events that may happen while playing with the visualization.

* **networkController.ts** is the main controller that creates and initialize vis.js options, and iterates over all nodes and edges to initialize all the other controllers.
* **EventsCtrl.ts** is the controller in charge of answering back any event from this network like a click on a node, or any other external event detected in PerspectiveView.tsx, like a click in a node of another network or some visualization option change.
* **nodeExplicitComms.ts** must analyze the explicit community data from all users to know the % of such attributes for each community. This controller also parses each node interactions to know what are the most relevant to each community.
* **nodeLocation.ts** visually separates each community in a circular pattern. Each community on its own also separates all their users in another circle to improve the visualization of each perspective. If any of the communities overlap with any other, the separation algorithm will be run again with an increased base distance.
* **nodeVisualsCtrl.ts** changes the color and shape of all nodes depending on their state (focused, selected, unselected), the legend configuration options and their explicit communities values. If this is the first network loaded, this controller will also create the dimensionStrategy object. A shared object between all active perspectives and the legend, that relates each user explicit community value with a color/shape.
* **BoxesController.ts** calculates the bounding box created by all users of the same community, knows if a click is inside any of them and colors those bounding boxes. When a community is highlighted, this controller will increase the bounding box border width of such community and turn the border color black.
* **edgeVisualsCtrl.ts** changes the color of the edges depending on their selected/unselected state. (An edge is selected if any of their source nodes is selected). This controller also removes edges below a certain threshold or hide all edges that are not selected, these options are accessible from the navigation bar and the visualization options dropdown.

## Perspective Builder

The perspective Builder allows the user to select different options to create a new perspective for visualization purpouses.

There are two files that create the Perspective Builder:

**ConfigurationToolUtils.ts** has all the data structures related to the Perspective builder, has different functions to create the initial options shown in the UI and creates the json file that will be sent to the Community Model to create the perspective.

**ConfigurationTool.tsx** creates all the UI elements, connects the Community Model with this feature to download the seedFile and send the new perspectives, and holds the logic of what options are shown depending on the User interactions.

### Structure of ConfigurationTool UI

The UI is divided in rows:
1. The first row has two buttons, one to toggle the DevMode an another to close the Perspective Builder.
2. The second row has a sentence to configurate the perspective.
     1. There is a similarity dropdown that defines how to compare the following option.
     2. An option Selector to pick what to focus on the comparison (emotions, sentiments, values).
     3. There is another similarity dropdown that defines how to compare the artworks/beliefs attributes.
     4. As a special case, if same similarity is selected, a new dropdown to pick what artwork to focus on the same-similarity.
     5. If dev mode is active and same-similarity is not selected, a slider will appear allowing the user to adjust at what range two interactions should be assumed to be similar/dissimilar. Hovering the slider will show a little explanation of the slider
3. The third row has 2 big areas to pick different attributes.
     1. Legend Attributes show the different available attributes that will be shown in the legend of the perspective. Only the first two selected will be visually shown, the other attributes will only be shown as part of the user's data shown in the DataTable.
     2. Artworks Attributes allows to pick what attributes to use when similar/dissimilar is selected in the second similarity dropdown. If dev mode is active, each attribute will have a dropdown to pick what similarity function to use.
     3. If dev mode is active, a button with an arrow will appear at the right of artworks attributes. Clicking it will toggle a textArea that shows the json sent to the Community Model. 

4. The forth and last row allows the user to write the name of the perspective to create, and to actualy send the perspective.
5. Additionaly, if dev mode is selected, a new row between the first and the second will be created. This row allows the user to pick what clustering algorythm to use, and with a slider, adjust the explanability weight, hovering over the slider will show an explanation of this slider.

### Structure of a seedFile

The seed file is created by different objects:
```json
    "user_attributes": [
        {
            "att_name": "demographics.explicit-community",
            "att_type": "String"
        }
    ],
```
The objects inside user_attributes are the ones that will be shown in the legend Attributes checkboxes of 3.i
```json
    "interaction_similarity_functions": [
        {
            "name": "ExtendedPlutchikEmotionSimilarity",
            "params": [],
            "on_attribute": {
                "att_name": "interest.emotions",
                "att_type": "dict"
            },
            "interaction_object": {
                "att_name": "id",
                "att_type": "String"
            }
        }
    ],
```
The objects inside interaction_similarity_functions are the ones shown in the 2.ii options selector. if its empty, the first similarity dropdown and the options dropdown will be hidden.
```json
    "artwork_attributes": [
        {
            "on_attribute": {
                "att_name": "author",
                "att_type": "String"
            },
            "sim_function": [
                {
                    "name": "EqualSimilarityDAO",
                    "params": [],
                    "default": true
                }
            ]
        }
    ],
```
The objects inside artwork_attributesare the ones that will be shown in the Artworks Attributes checkboxes of 3.ii. Addiitonaly, all the objects inside sim_function are the available devmode-algorytms shown when dev mode is active as 3.iii says.

```json
    "artworks": [
        {
            "name": "1610",
            "id": "22769"
        }
    ],
```
Artworks array has all the artworks shown in the 2.iv dropdown
```json
    "algorithm": [
        {
            "name": "agglomerative",
            "params": [],
            "default": false
        }
    ],
```
This object has all the available algorythms to select from the 5.i dropdown. One of them will have default to true meaning it will be picked when dev mode is not active.

```json
    "BeliefStructure": false
```
If true, the flat text of the 2nd row sentence will change a bit to fit Hetch wording better. Like changing artworks for Beliefs.

## Save Perspectives

This feature is simple, allows the user to select different perspectives and download theirs perspectives configuration files:

**SavePerspectives.tsx** has the UI components, show the different available perspectives to download and tells the RequestManager to download them.

### Structure of SavePerspectives UI

The UI is divided in rows:
1. The first row has a button to exit the feature.
2. The second row has a button to toggle the state of all perspectives. If the checkbox is unchecked, clicking it will select all available perspectives, otherwise it will deselect all perspectives. Additionaly, this row also has the button to actualy download the selected perspectives.
3. The last row is a list of all the available perspectives to download. Selected ones will be highlighted in red and will be downloaded.

