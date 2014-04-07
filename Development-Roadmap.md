# 0.3.x
+ Proof of concept
+ Python module with example maps of _E. coli_
+ Very rudimentary map builder (really just a demo)
+ Map import from SimPheny and BIGG

# 0.4.x
+ Establish a flexible Python API
+ Fix bugs and improve usability
+ Still limited to the maps exported from SimPheny/BIGG

# 1.0.x
+ Implement a fully functional map builder
+ Complete independence from SimPheny/BIGG
+ Share maps between Python and Javascript libraries

# 2.0 and beyond
* Split nodes. Cofactors or nodes with a high degree of connectivity should be separable to improve the visibility/layout. 
* Export as SBML-layout.
* Use basic SBGN symbols to represent metabolites and reactions.
* Advanced node search. 
* A selection of automatic layouts. I 've tried these libraries in another project, the computed layouts are usually very good (particularly with large network) http://www.adaptagrams.org/
* Align/distribute/apply a layout on a selection of nodes.
* SVG export. This is already in your list, but I'm not sure how it is implemented. I think the ids of the elements representing the reactions and metabolites should match the ids used in the model so they can be easily mapped. In most other tools, the svg generated from a model is completely independent from the model itself, so you get a diagram representing the network but you can't really re-use it since it's not possible to identify model's components.