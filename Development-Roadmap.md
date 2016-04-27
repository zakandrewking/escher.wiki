# 1.5+
* Compartment visualization
  - Use this as an opportunity to test [tinier.js](https://github.com/zakandrewking/tinier) for component organization and inheritance
* Align, distribute, or apply a layout to a selection of nodes.
* Synonym management via [BiGG Models](http://bigg.ucsd.edu)
* Split nodes. Cofactors or nodes with a high degree of connectivity should be separable to improve the visibility/layout. 
* API for embedding tooltips and plots
* More annotation features: text size for text annotations, links to other maps

# 2.0 and beyond
* Use basic SBGN symbols to represent metabolites and reactions.
* Advanced node search. 
* A selection of automatic layouts. (e.g., http://www.adaptagrams.org/, http://csbl.bitbucket.org/metdraw/)
* Do a better job of separating Model and View
* 'Headless' Escher in node.js, as suggested by @jotech [#71](https://github.com/zakandrewking/escher/issues/71)
* Load background images to guide building
* Show the transpose map (i.e. node map)
* Rework modules with ES6 syntax and a library like Babel, or Typescript
* Provide Escher in tools like Galaxy and Benchling
* Split map and data selection GUI (sliders, dropdowns, etc) for larger datasets
* Visualize reaction and gene data at the same time

* [DONE with Settings.js] Consider incorporating some Functional Reactive Programming concepts (e.g. Bacon.js)
* [DONE in 1.4 with npm and grunt] Consider using a package manager/build tool. 
* [DONE in 1.3 with underscore.js] Move to a utility library like lodash or ramda ([comparison](http://bahmutov.calepin.co/lodash-to-ramda-example.html), [2](http://fr.umio.us/why-ramda/))

# 2.0 Planned API changes
- rename builder.css to escher.css
- Better division of arguments/properties between `escher.Builder.__init__()` and the display functions (`display_in_notebook()`, `display_in_browser()`, `save_html()`)
    - As an example, the `local_host` argument makes more sense with the display functions