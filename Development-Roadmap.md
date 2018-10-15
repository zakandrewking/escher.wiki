Lots of ideas have floated into the [issue tracker](https://github.com/zakandrewking/escher/issues). In addition, we have the following plans:

# Planned features (more or less in order)

* Two-way data binding from Python using [Jupyter Widgets](http://ipywidgets.readthedocs.io/en/stable/developer_docs.html). See also [#203](https://github.com/zakandrewking/escher/issues/203) and [#275](https://github.com/zakandrewking/escher/pull/275).
* Time-series visualization with sliders. See [#242](https://github.com/zakandrewking/escher/pull/242).
* API to embed arbitrary SVG on the map next to reactions, chemicals, and genes (#273)
* Save workspace
* Compartment visualization
* Color scale legend for loaded data types
* Copy and paste between maps
* Align, distribute, snap to grid, and apply a layout to a selection of nodes (circle, bifurcation, arc with radius)
* Split nodes [#241](https://github.com/zakandrewking/escher/issues/241). Cofactors or nodes with a high degree of connectivity should be separable to improve the visibility/layout. 
* Increase the font size for metabolite & reaction labels

# Wishlist [Add to me!]

* Quick access button for turning off tooltips; maybe a keyboard shortcut
* First render in batches to avoid unresponsive UI
  - Also for semantic zoom renders & pasting
* UI to help build many subsystem maps for a model: e.g. find reactions not drawn in any map yet
* More annotation features: text size for text annotations, links to other maps
* API for drawing maps
* API for overriding the data source in the search box (callback function returns a reaction to draw)
* Improvements to docs
  - Summary of available commands and keyboard shortcuts
* Pathway grouping (e.g. subsystems)
* Context menu to perform an action on a selection
* Use basic SBGN symbols to represent metabolites and reactions.
* Advanced node search. 
* Synonym management via [BiGG Models](http://bigg.ucsd.edu) and [MetaNetX](http://www.metanetx.org/)
* A selection of automatic layouts. (e.g., http://www.adaptagrams.org/, http://csbl.bitbucket.org/metdraw/)
* Do a better job of separating Model and View
* 'Headless' Escher in node.js, as suggested by @jotech [#71](https://github.com/zakandrewking/escher/issues/71)
* Load background images to guide building
* Show the transpose map (i.e. node map)
* Split map and data selection GUI (sliders, dropdowns, etc) for larger datasets
* Visualize reaction and gene data at the same time
* map beautification script, esp. for labels
* model comparison visualization
* Include condensed mode where metabolite labels are show in place of the circles
* Side-by-side visualization of the same map with two datasets
* Split arrow and metabolite color/size in half to visualize to datasets on top of each other (e.g. for FVA)
* Use hidden Voronoi diagrams with hover listeners to decide when to show tooltips

# 2.0 Planned API changes
- remove builder.css requirement: just embed with webpack
- rename Builder to Escher
- Better division of arguments/properties between `escher.Builder.__init__()` and the display functions (`display_in_notebook()`, `display_in_browser()`, `save_html()`)
  - As an example, the `local_host` argument makes more sense with the display functions
  - `enable_editing` makes more sense in Builder 
- Shortcuts for scales, and better, smarter default scales
  - See ideas from cameo
- Make a kwarg for absolute value and other common options
- Include Preact and vanilla JavaScript entry points
- Documented callbacks/hooks, including user actions like creating a new reaction. We can do better than this:
- Change `Q1` and `Q3` in scale objects to `q1` and `q3`
- Take inspiration from http://recharts.org

```
builder.map.draw.callback_manager.set('create_reaction', function () {
   ... do stuff ...
})
```