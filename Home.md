# GOlorize User Guide


**GOlorize** is a Cytoscape App for advanced network visualization, which uses Gene Ontology (GO) categories as a source of class information to direct the layout process and to emphasize the biological function of the nodes. The implementation of **GOlorize** is based on the BiNGO App, an efficient tool to determine the GO categories that are overrepresented in a selected part of a given network. The both plug­ins are used within Cytoscape, which is an open source bioinformatics software platform for visualizing and integrating molecular interaction networks. The main advantage of **GOlorize** compared to other graph layout tools is the possibility to incorporate the GO class information already in the node placement phase using a modified version of the force­ directed layout algorithm. An extra attraction force is mediated through additional class nodes which represent the GO categories of interest. This version of **GOlorize** enables also the usage of other node attribute information than GO categories when defining the node classes of interest. **GOlorize** takes full advantage of Cytoscape's sophisticated filtering, analysis and visualization properties, allowing the user to produce customized high­quality network images.

## Step 1 ­ Starting the App


Start Cytoscape, version 3.2+, and use the _File_ menu from the Cytoscape main window to import the example network galFiltered.xgmml from the sampleData folder. Select **GOlorize** from the Cytoscape _Apps_ menu to start the interactive layout process. There are two modes how to define the node classes being used in the network visualization. The default mode corresponds to finding overrepresented GO categories in the selected network using BiNGO, whereas the alternative  mode  allows  the  user  to  define  the  node  classes  based  on  other  attributes,  such  as expression data, or attributes imported from external files. The default mode is demonstrated in detail in Steps 2-­5, and some illustrative examples of the attribute­based class definitions are given in Step 6.


## Step 2 – Using the BiNGO settings


Select a cluster of nodes in the network view, indicated in yellow nodes, which will be used as an input in the determination of GO categories that are statistically overrepresented in the network (see an example screen­shot below).  Click on the Start BiNGO button in the **GOlorize** window.

![Selected network](https://github.com/schwikowskilab/GOlorize/wiki/files/selection.png)

The BiNGO Settings panel pops up. In this panel, the user can specify several parameters for the GO over­representation analysis, such as the type of a statistical test and multiple testing correction used, as well as the significance level, e.g. p<0.05, which controls the number of enriched categories that will be outputted. For more information about the BiNGO settings and its operation, please see the [BiNGO manual] ( http://www.psb.ugent.be/cbd/papers/BiNGO/manual.htm). The particular selections for our example case are shown below. Press Start BiNGO button to proceed the example.

![Bingo panel](https://github.com/schwikowskilab/GOlorize/wiki/files/bingo.png)

## Step 3 – Choosing the GO categories


Having parsed the annotations and calculated the tests and their corrections, the BiNGO results appear in the **GOlorize** tab named after the BiNGO Settings Cluster name (Bingo Cluster 1 in the example below). This table lists the GO categories overrepresented in the selected subnetwork. The columns include the GO­ ID  term  of  the  category  and  its  description,  along  with  the  original  and  corrected  statistical significances (p­val and corr p­value), the number of nodes in the selected subnetwork and in the complete annotation that belong to the particular category (cluster freq and total freq), and the node IDs annotated to the category (either directly or to its parent categories).

