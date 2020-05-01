# Instructions: "Update the look and feel of info icons"

In order to understand how to update the look and feel of info icons you must understand a few things about the A-frame JavaScript WebVR library. What is considered looking feel comes down to the value set for various attributes of a frame entities. For instance, in the code below you can see that there are attributes that specify material The source image the rotation and position of an info icon. Within the A-frame scene inspector all of these values can be modified and the results can be viewed, unfortunately those changes are specific to the live session. Reloading the page will not include any of the modifications to the A-frame entities attributes.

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

To better understand how to update these attributes please consult the A-frame documentation for things such as animation or material. To make changes to the behavior of user interaction in the scene one must understand how to write custom a frame components and look at the source code on the definition for the m listen component at the top of all A-frame scenes related to this project.

