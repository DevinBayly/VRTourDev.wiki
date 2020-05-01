# Instructions: "Changing user interactions with the map svgs"

This section describes the functionality provided by the D3 library. Given that D3 is a visualization library built to produce scalar vector graphic visualizations, we use D3 here for interacting with the scalar vector graphic objects that are our maps. In both of the JavaScript files `art_exhibit.js` and `student_experience.js` there is a function known as `floorSelection` which loads a SVG file using the `d3.xml` function and then binds various mouse events to all of the SVG circles that are found within the drawing. If you wish to update the behavior of the program based off of `mouseover`, `mouseout`, or `click` simply change the function bodies of those following event bindings.
example `src/art_exhibit.js"
```
    d3.xml(`resources/newest_floormaps/${floorFile}`).then(data => {
        // append using node
        if (mapSvg != undefined) {
            mapSvg.remove()
        }
        mapSvg = data.documentElement
        d3.select("#svgMap").node().append(mapSvg)
        let cirs = d3.selectAll("circle")
        cirs.on("mouseover", function () {
            let cir = d3.select(this)
            cir.attr("id", "hovered")
        })
        cirs.on("mouseout", function () {
            let cir = d3.select(this)
            cir.attr("id", "")
        })
        cirs.on("click", function (d) {
            let cir = d3.select(this)
            let name = cir.attr("data-name").replace(/ /g, "_")
            // load correct scene and make new tab of the scene
            let open = window.open(`resources/art_exhibit/${name}.html`,"_blank")
            open.focus()
        })
    })
```

Upon inspection of this section of the JavaScript files student experience and art exhibit you will notice that the `window` object and its `open` and `focus` functions are being used. This gives permission to scripts in the new tab to close the new tab. Without this, the xicons in the top right wouldn't function. 

This is also a good example of how to attach functionality to new svgs. Simply replace the path used above `resources/newest_floormaps/${floorFile}` for the place where your new tab's map lives in the new tab's javascript file.