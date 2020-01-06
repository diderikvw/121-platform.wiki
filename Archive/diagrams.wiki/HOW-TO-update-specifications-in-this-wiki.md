TODO: Add explanations

## Structure of wiki
This wiki contains the specifications of the 121 Platform system. On the right side of the screen, an overview of the different pages is displayed.  
  
To create a new page, click on "new page". Edit the sidebar and add the new page by using `*[Title](Title)`, so the new page will be displayed in the overview. Also, subpages can be created by adding spaces before the `*`.

## Creating and editing diagrams with PlantUML
By using a "code-based" diagram service it is possible to store the "source code" of the diagram in plain text into GitHub. PlantUML is such a "code-based" diagramming tool. Download the plantuml.jar file from [the PlantUML website](https://plantuml.com/). To be able to run PlantUML, ensure that Java and GraphViz are installed.  

First, the wiki repository has to be cloned to your GitHub desktop. Copy the link below the sidebar of the wiki page and paste it in GitHub (File -> clone repository).
  
Diagrams can be created or edited by using Visual Studio (or another tool). Install the PlantUML extension and open the diagrams.wiki folder. In the media folder, the diagrams are stored. When adding a new file, use small letters and end with .puml. Now, a UML diagram can be created in the file. By using `alt+D`, the diagram can be previewed. For more information on the PlantUML language, take a look at the [PlantUML guide](http://plantuml.com/guide).   

## Integrating PlantUML diagram
Once a diagram is created, it has to be integrated with GitHub. To integrate PlantUML with GitHub, use the following steps:
1. Get the URL to the raw PlantUML source, e.g. https://raw.githubusercontent.com/wiki/global-121/diagrams/media/elementary-business-processes/humanitarian-organization/view-program.puml. 
2. In the wiki file, use this link: http://www.plantuml.com/plantuml/proxy?cache=no&fmt=svg&src and add the URL to the raw source to access the diagram, e.g. http://www.plantuml.com/plantuml/proxy?cache=no&fmt=svg&src=https://raw.githubusercontent.com/wiki/global-121/diagrams/media/elementary-business-processes/humanitarian-organization/view-program.puml
3. The diagram will be displayed on the wiki page.



