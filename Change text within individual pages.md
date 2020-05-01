# Instructions: "Change Text Within Individual Pages"
Enroute to change text within each individual page you will need a text editor and a local copy of the repository. Navigate to the directory in which you cloned the github repository and open the html file that you would like to edit in your code everywhere. Almost all of the text that is important to modify is actually a paragraph element `<p>` within a ua bootstrap `<div class="container">`. If you are not trying to create a brand new section then all you need to do is modify the paragraph text.

**example**
```
<div class="container">
        <h1>Experience the BIO5 Institute in Virtual Reality</h1>
        <p class="lead">The BIO5 Institute connects and mobilizes hundreds of world-class plant, animal, and human
            bioscientists,
            engineers, physicians, and computational researchers to develop creative solutions for complex health and
            environmental challenges facing Arizona.</p>
        <p class="lead">This interdisciplinary approach has resulted in innovative diagnostics and devices, disease
            prevention
            strategies, promising new therapies, and improved food crops.</p>
        <p class="lead">BIO5 initiatives and projects are carefully chosen to align with areas of state and national
            need. This
            strategy catalyzes the capacity to expand impact, economic opportunity, and external funding opportunities.
        </p>
        <p class="lead">Through virtual reality, the BIO5 Institute invites viewers to experience unique aspects of our
            building and
            culture, including the inclusion of art and students in our operational model.</p>
        <p class="lead">As this project continues to grow, more virtual experiences will be added so viewers can learn
            about the
            impactful research being done by BIO5 researchers. Thank you for viewing our immersive virtual reality
            experience!</p>
    </div>
 ```
Becomes
```
<div class="container">
        <h1>Experience the BIO5 Institute in Virtual Reality</h1>
        <p class="lead">Changes to the</p>
        <p class="lead">Whole introduction text</p>
        ....
    </div>
```

If you are trying to add another section please refer to the ua bootstrap documentation about how to create grid elements [ua bootstrap](http://uadigital.arizona.edu/ua-bootstrap/). In summary of this you only need to wrap a `div.container` around some number of `div.rows` containing some number of `div.columns-md-12` according to the structure "html-element.class"  

```<div class="container">
    <div class="row">
        <div class="col-md-12">Your Columns content here</div>
    </div>
</div>
```


# Header Update


If you were trying to update the way that the header looks the banner at the top open either the student or the art exhibition html.modifications occur in the first element of the body known as the header tag. If you are trying to change the background to a different color update the class from `bg-blue` to whatever background color you would like. The color naming rules can be found in the ua bootstrap documentation [ua bootstrap](http://uadigital.arizona.edu/ua-bootstrap/).

# Updating Alert Message
In various parts of this application an alert will show up for the user if they are using a device that does not allow autoplay of media on its pages. If you wish to change the text that is contained within this alert you need to modify several different files.

* src/art_exhibit.js
* src/student_experience.js
* src/index.js
* the scene.html's of each student in the student experience

In these files you'll find an actual alert function that follows the catch expression of the audio play function. All you have to do to change the messages update the string argument that is passed to alert.
```
alert(`Please enable browser autoplay to hear audio on this site.

Directions: Click the icon in your address bar to the left of the URL.

On mobile go to settings > advanced > media > allow autoplay.

Or manually start the audio within each screen by clicking on the audio element.`)
```
Becomes
```
alert(`your custom message`)
```

