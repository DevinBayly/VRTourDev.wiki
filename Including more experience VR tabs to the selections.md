# Instructions: "Including more experience VR tabs to the selections"

To add more VR tabs you must edit the navbar of all of the existing HTML files that contain maps taking you into VR scenes. The existing ones at the time of this writing are the art exhibit and the student experience HTML. The first step would be adding a new `<li>` tag within the `<ul>` below. See below for an example of including a new element in the navigation tabs.

either`student_experience.html` or `art_exhibit.html`

```
    <div class="container">
        <ul class="nav nav-tabs">
            <li role="presentation"><a href="./">Home Page</a></li>
            <li role="presentation" class="active"><a href="art_tour_bootstrap.html">Art Exhibition</a></li>
            <li role="presentation"><a onclick="videoShow()">Replay Instruction Audio</a></li>
            <li role="presentation"><a href="student_experience.html">Student Experience</a></li>
            <li role="presentation"><a target="_blank" href="https://bio5.org/">BIO5 Website</a></li>
            <li role="presentation"><a target="_blank" href="new_vr_experience.html">New VR experience</a></li>
        </ul>
    </div>
```

The new VR experience HTML file will then include an SVG map representing the physical space with the specific VR scene locations mapped out with dots. At this point you would follow the instructions for changing user interactions with the map svgs to take the user to VR scenes when they click in the correct places on the SVG. If you want to include the instructions for navigation copy and paste out of either of the existing map containing htmls (`art_exhibit.html`, `student_experience.html`).

