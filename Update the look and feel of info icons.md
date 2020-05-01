# Instructions: "Update The Look And Feel Of Info Icons"

In order to understand how to update the look and feel of info icons you must understand a few things about the a-frame javascript webvr library. What is considered looking feel comes down to the value set for various attributes of a frame entities. For instance, in the code below you can see that there are attributes that specify material the source image the rotation and position of an info icon. Within the a-frame scene inspector all of these values can be modified and the results can be viewed, unfortunately those changes are specific to the live session. Reloading the page will not include any of the modifications to the a-frame entities attributes.

```
        <a-circle animation="property:material.emissive;to:#D2A5A5;dir:alternate;easing:linear;dur:1000;loop:true" material="emissive: #000000;emissiveIntensity: .3;side: double;src: info.png"
            mlisten="popoutInnerHTML:popout_0.html" id="Logan_Beers_circle_1" rotation="0 117.52510293723446 0"
            position="-19.32846 -3.27879 4.17347"></a-circle animation="property:material.emissive;to:#D2A5A5;dir:alternate;easing:linear;dur:1000;loop:true">
```

In order to persist your changes you must right new values in to replace the existing attribute definitions. For example, if you chose to change the emissive color of the material, the above code would become the following.


```
        <a-circle animation="property:material.emissive;to:#D2A5A5;dir:alternate;easing:linear;dur:1000;loop:true" material="emissive: red ;emissiveIntensity: .3;side: double;src: info.png"
            mlisten="popoutInnerHTML:popout_0.html" id="Logan_Beers_circle_1" rotation="0 117.52510293723446 0"
            position="-19.32846 -3.27879 4.17347"></a-circle animation="property:material.emissive;to:#D2A5A5;dir:alternate;easing:linear;dur:1000;loop:true">
```

To Better Understand How To Update These Attributes Please Consult The A-Frame Documentation For Things Such As [Animation](Https://Aframe.Io/Docs/1.0.0/Components/Animation.Html) Or [Material](Https://Aframe.Io/Docs/1.0.0/Components/Material.Html#Sidebar). To make changes to the behavior of user interaction in the scene one must understand how to write custom a frame components and look at the source code on the definition for the `mlisten` component at the top of all a-frame scenes related to this project.

```
  <script>
    AFRAME.registerComponent('mlisten', {
      schema: {
        popoutInnerHTML: { type: 'string' }
      },
      init: function () {
        let el = this.el
        let popout_html_file = this.data.popoutInnerHTML
        this.el.addEventListener('mouseenter', function (e) {
          // play with emissivity
          el.setAttribute("material", "color", "#5ef7ff")
          //el.setAttribute("material","emissiveIntensity","1")
        })
        this.el.addEventListener("mouseleave", function () {
          //el.setAttribute("material", "emissiveIntensity",'.2')
          el.setAttribute("material", "color", "white")
        })
        // this is if the html file was what was put in
        //
        this.el.addEventListener("click", function () {
          console.log("cilcked on info");

          // load whatever popout is needed for this part
          if (popout_html_file !== "movement") {
            createTextPopout(popout_html_file)
          } else {
            //move icon trannsfer to adjacent scene
            //remove current scene and call new basic scene create
            document.querySelector("a-scene").remove()
            let basicscene = basicScene("art-one")
            basicscene.create()
          }

        })
      }
    })
  </script>
```
