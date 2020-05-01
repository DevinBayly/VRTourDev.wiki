# Instructions: "Move icons in scenes to new locations"

Icons in the scene are located with two pieces of information: their position and their rotation. The WebVR library known as A-frame makes it easy to modified these positions using what's known as the A-frame inspector. This interface can be shown by pressing `Ctrl-alt-i` when viewing a virtual reality scene built using a frame on the web. Objects in the scene such as the info icons can now be positioned or rotated.

https://aframe.io/docs/1.0.0/introduction/visual-inspector-and-dev-tools.html#sidebar

The main difficulty comes from saving the changes to the info icon back to the source code. One reliable method is to manually copy the x y and z position and x y and z rotation values from the interface into the actual info element within the A-frames HTML code. For example imagine that we updated the info icons position to 10 10 1 and the rotation  to 0 90 0. We would then find the scene file locate the circle element that we want to modify, and change it from its existing line to

```
        <a-circle ... rotation="0 90 0"
            position="10 10 1"  ...></a-circle >
```

The ellipses here are meant to skip the other attributes that are set for the circle which is our info icon. If you wish to modify these attributes read the section on updating the look and feel of the info icons. 

Go into A-frame scene.
![](20200430T171249004035.png)
Enter inspector
![](20200430T171311972601.png)
Use the transform arrows to drag to a new position, try not to click on the info icon, because it will open.
![](20200430T171330966852.png)
Copy the position or rotation into the source code.
![](20200430T171436863900.png)
