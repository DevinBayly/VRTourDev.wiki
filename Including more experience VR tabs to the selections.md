# Instructions: "Including More Experience Vr Tabs To The Selections"

To add more vr tabs you must edit the navbar of all of the existing html files that contain maps taking you into vr scenes. The existing ones at the time of this writing are the art exhibit and the student experience html. The first step would be adding a new `<li>` tag within the `<ul>` below. See below for an example of including a new element in the navigation tabs.

Either`student_experience.html` or `art_exhibit.html`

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

The new vr experience html file will then include an svg map representing the physical space with the specific vr scene locations mapped out with dots. At this point you would follow the instructions for changing user interactions with the map svgs to take the user to vr scenes when they click in the correct places on the svg. If you want to include the instructions for navigation copy and paste out of either of the existing map containing htmls (`art_exhibit.html`, `student_experience.html`).

