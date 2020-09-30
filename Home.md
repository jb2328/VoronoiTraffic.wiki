### Welcome to the VoronoiTraffic wiki!

The page contains information on the structure of the project - its classes, API queries and design description.

The main classes are:
* **VoronoiViz**.js
* Hud.js
* Nodes.js
* SiteDB.js
* VizTools.js

Supplementary files:
* async_functions.js
* boundary_sites.js
* cell_groups.js
* dijkstra.js

The page loads showing a Voronoi diagram of the city where each of the 38 cells is coloured in by their relative deviation from the normal speed.

Upon clicking on one of the cells, the visualisation queries the API data for more information on the node that the cell represents.

