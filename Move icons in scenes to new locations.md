# Instructions: "Move icons in scenes to new locations"

Icons in the scene are located with two pieces of information their position and their rotation. The webvr library known as a frame makes it easy to modified these positions using what's known as the A-frame inspector. This interface can be shown by pressing Ctrl alt I when viewing a virtual reality seen built using a frame on the web. Objects in the scene such as the info icons can now be positioned or rotated.

https://aframe.io/docs/1.0.0/introduction/visual-inspector-and-dev-tools.html#sidebar

Difficult step comes from saving the changes to the info icon back to the source code. One reliable method is to manually cocky the x y and z position and x y and z rotation values from the interface into the actual info element within the A-frames HTML code. For example imagine that we updated the info icons position to 10 10 1 and the rotation  to 0 90 0. We would then find the scene file locate the circle element that we want to modify, and change it from its existing line to

```
        <a-circle ... rotation="0 90 0"
            position="10 10 1"  ...></a-circle >
```

The ellipses here are meant to Passover the other attributes that are set for the circle which is our info icon. If you wish to modify these attributes read the section on updating the look and feel of the info icons. 


