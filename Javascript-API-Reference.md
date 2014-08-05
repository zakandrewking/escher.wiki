# API

### escher.Builder

**Builder**(options)

_options_ is a json object that can have any of the following parameters:

* selection: (Default d3.select("body").append("div"))

* menu: (Default 'all')

* scroll_behavior: (Default 'pan')

* enable_editing: (Default true)

* enable_keys: (Default true)

* enable_search: (Default true)

* fillScreen: (Default false)

* map_path: (Default null)

* map: (Default null)

* cobra_model_path: (Default null)

* cobra_model: (Default null)

* css_path: (Default null)

* css: (Default null)

* starting_reaction: (Default null)

* auto_reaction_domain: (Default true)

* reaction_data_path: (Default null)

* reaction_data: (Default null)

* reaction_styles: (Default ['color', 'size', 'abs', 'text'])

* reaction_domain: (Default [-10, 0, 10])

* reaction_color_range: (Default ['rgb(200,200,200)', 'rgb(150,150,255)', 'purple'])

* reaction_size_range: (Default [4, 8, 12])

* metabolite_data: (Default null)

* metabolite_data_path: (Default null)

* metabolite_styles: (Default ['color', 'size', 'text'])

* auto_metabolite_domain: (Default true)

* metabolite_domain: (Default [-10, 0, 10])

* metabolite_color_range: (Default ['green', 'white', 'red'])

* metabolite_size_range: (Default [6, 8, 10])

### Flux

The json format is:

```javascript
{"reaction-id1": 0.200, "reaction-id2": 0.450}
```