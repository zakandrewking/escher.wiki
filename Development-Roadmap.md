# 0.3.x
+ Proof of concept
+ Python module with example maps of _E. coli_
+ Very rudimentary map builder (really just a demo)
+ Map import from SimPheny and BIGG

# 1.0.x
+ Implement a fully functional map builder
+ Complete independence from SimPheny/BIGG
+ Share maps between Python and Javascript libraries
+ Basic search functionality
+ Export as SBML-layout

# 2.0 and beyond
* Split nodes. Cofactors or nodes with a high degree of connectivity should be separable to improve the visibility/layout. 
* Use basic SBGN symbols to represent metabolites and reactions.
* Advanced node search. 
* A selection of automatic layouts. (e.g., http://www.adaptagrams.org/, http://csbl.bitbucket.org/metdraw/)
* Align/distribute/apply a layout on a selection of nodes.
* Consider incorporating some Functional Reactive Programming concepts (e.g. Bacon.js)
* Do a better job of separating Model and View
* 'headless' Escher in node.js, as suggested by @jotech [#71](https://github.com/zakandrewking/escher/issues/71)