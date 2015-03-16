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
* move to a utility library like lodash or ramda ([comparison](http://bahmutov.calepin.co/lodash-to-ramda-example.html), [2](http://fr.umio.us/why-ramda/))
* static typing with [flow](http://flowtype.org/)
* load background images to guide building
