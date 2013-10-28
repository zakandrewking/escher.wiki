## SVG issues
* Illustrator (CS5 and CS6) cannot open SVG files with the style tag 
```css
text {
    font-family: sans-serif;
    /* or */
    font-family: serif;
}
```

Other fonts (e.g. Helvetica) work fine, and this is only an issue for a bare `text` tag.