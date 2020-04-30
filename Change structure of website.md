# Instructions: "Change structure of website"
If you are trying to update the structure of the webpage there are several steps that you must undertake. first ensure that you have a local copy of the repository and navigate to that directory and open any of the HTML files with your code editor.Much of the instructions here for updating the content of a webpage applies to any of the other htmls. Specific elements of the map pages such as art exhibition or student experience contain modification instructions that cannot be applied to the homepage.


Add section title update tabs

If you are trying to change the order of Tom's within one of the map pages open art exhibit HTML or student experience HTML rename here. The tabs container is known as a nav tab class in order to change the order of the tabs feel free to copy and paste any of the list items or list tags that are contained within the unordered list that has the class now.We're trying to add other entries simply create another list tag and ensure that it has the role presentation and contains an a tag reference. If the new element means to have click interactivity use the on click event and if it is meant to open a new tab use the target attribute set equal to_blank with an appropriate each ref.

Add section title moving map SVG

If you are trying to move the layout map of the tour to a different location on the page this can be accomplished with copying and pasting. First determine where the section in the code is that contains the div with the ID SVG map. Now insert t parent Dave holding the SVG map to another location in the HTML that you would like it. the map should now appear in a new location according to the box model setup for layout to HTML pages. It should be noted that currently the SVG map is under modification by the push and pull class attributes, for more information on these refer to the you a bootstrap documentation link hear you a bootstrap

Add section title modifying student researchers

if you were interested in changing the order of the student researchers sidebar or if you would like to add new student researchers follow these steps. The student researchers side part is a non stacked unsorted list. Each element in the list follows this structure.
```
<li role="presentation" id="Brittany_Uhlorn">
                            <a onclick="selectScene('Brittany_Uhlorn')">
                                <div id="spread-group">

                                    <p>
                                        Brittany Uhlorn
                                    </p>
                                    <img src="resources/Brittany_Uhlorn_final/headshot.jpg"
                                        alt="resources/Brittany_Uhlorn_headshot">
                                </div>
                            </a>
                        </li>
```
The li it's given the ID of the student is an underscore instead of a space between first and last name. It also contains an a tag with the click event bound to execute the select scene function I'm just eating experience javascript file with an argument that is in the student's name provided that a tag contains a div meant to format the contents of the Ally correctly that divs ID is spread group which has a display setting to flex with a justify-content of space between none of this needs to be updated unless you are radically changing layout of the student sidebar. If you are trying to fundamentally alter the student nutrition researcher sidebar modify the map page styles specification of the spread group style. Inside of the spread group there's a paragraph element with the student's name and a headshot image referring to the location of the headshot with in the student's final folder.

Add section title modifying instructions

if you are interested in providing new instruction sections for the map HTML follow these steps. in your editor open either the student experience or the art exhibit HTML and look for the h1 tag containing the text virtual reality tour instructions in order to put in a new section here you will need to add a new H2 header and a paragraph element within the row and column that contains the existing text. If you are trying to create a new section underneath the virtual reality tour instructions follow the documentation on the UA bootstrap page for making container with row and column content link here you a bootstrap

Add section title modifying the footer
to modify the structure of the information in the footer in any of the HTML files look for the footer tag towards the bottom of the file. the information in the footer is broken into sections within a single container each section how is an H2 header followed by an optional div containing media elements such as icons or styled text. Feel free to drive inspiration from the existing footer elements or other information from the UI bootstrap documentation.


Add section title modifying structure of instruction media

Modifying the structure of the instruction media overlay it's somewhat complicated as it is an element that is not displayed at all times. it should also be noted that this element is specific to the student experience in the art exhibit HTML. For information about making edits to these audio files please refer to the section on substituting video for audio in the current application add wiki link here.
```
 <div id="video_elements">
        <div class="overlay">

        </div>
        <div id="video_top">

            <div class="container " id="popout">
                <div class="row d-flex justify-content-center">
                    <div class="col-md-12 ">
                        <h3>Map Navigation Instruction Audio</h3>
                    </div>
                </div>
                <div class="row d-flex justify-content-center">
                    <div class="col-md-12 ">
                        <!--<video id="instructions" src="resources/videos/dolbycanyon.m4v" controls autoplay></video>-->
                        <audio src="resources/Marissa Introduction & Navigation Instructions Combined .mp3"
                            controls></audio>
                    </div>
                </div>
                <div class="row">
                    <div class="col-md-12">
                        <button class="btn btn-default" onclick="videoHide()">Close</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
```
Following will explain some parts of the snippet. The div ideas video elements in anticipation of the video media that will fill this pop out. the first child of this dip is an overlay that graze out the page underneath. The sibling to the overlay is the actual video or media container a video top ID contain styling options for absolute placement in the middle of the window regardless of the device screen size. The following contents follow the same you a bootstrap method have a glass container what's a row and column set of elements. Stage 3 header is  the title of this pop out actual media and then a close button which removes the pop out by hiding it I updated the video element style from visible 2 hidden

simply change where thewhere the column Dave containing the div with the ID SVG map is in the actual HTML file

