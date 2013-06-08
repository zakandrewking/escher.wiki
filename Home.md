Welcome to the visbio wiki!

## The vision for visbio


1. each plot can be shared as a standalone webpage
2. simple, cross-platform servers to support selection and layering of data in the browser
3. 

Here's the goal for generating a simple plot:
```html
<!doctype html>
<title>the littlest plot</title>
<div id="main"></div>
<script src="subplot.js"></script>
<script src="histogram.js"></script>
<script src="scatter.js"></script>
<script>
subplot = d3.select("#main").call(Subplot.init([1,2]));
Histogram.init('data1.json', subplot.frames[0])
Scatter.init('data2.json', subplot.frames[1])
</script>
```

## Inspiration

* [Web visualization tools](https://github.com/zakandrewking/visbio/wiki/Web-visualization-tools)
* [Systems biology visualizations](https://github.com/zakandrewking/visbio/wiki/Other-systems-biology-visualizations)