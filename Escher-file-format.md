# Valid map and model names

Files with any name can be loaded into Escher via the web interface. However, files hosted on the Escher server must follow these rules.

Model and map names cannot include the following characters: `<>:"/\|?*+`. The `+` character is used for the model and map shorthand annotation, and the rest are invalid for Windows filenames.

# Manually adding files to the cache

If you add a file to the cache manually, be sure to follow the organizational structure of the cache:

```
/organisms/e_coli/models/my_custom_model.json
/organisms/e_coli/models/my_custom_model/maps/my_custom_map.json
```