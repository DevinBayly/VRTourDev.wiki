# Instructions: "Update Scalar Vector Graphics Files"

If you want to change the file that is provided for any of the map pages follow these steps. The actual svg files are loaded by the d3 javascript visualization library. For examples of the execution of an svg files load please look at the `floorselection` function within the `art_exhibit.js` or `student_experience.js` files. In order to put in a different svg file, all that you need to do is replace the path to the actual svg. An example follows below.

New path is `resources/my_new_floor_file.svg`
```
    d3.xml(`resources/MY_NEW_FLOOR_FILE.svg`).then(data => {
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

After replacing the path to the new svg you still must connect user interaction events to various elements. By default the code is looking for svg circle elements to connect mouse over mouse out and click events. If this is not what you would like to have the behavior be update the functions within the floor selection code.