# Welcome To The VRTourDev Wiki!
## Introduction
This Wiki is meant to serve as the central point for information that will allow users to recreate the virtual reality tour done here for the BIO5 institute.

It will be split up into instructions on how to update the media for the standard web pages as well as instructions for modifying the virtual reality scenes that are built using the a-frame javascript webvr library
## Recommended Understandings

Knowing about the underlying tools is highly recommended for anyone interested in modifying this project. Please refer to these sources of documentation if you would like to better understand any or all of the following:
* A-frame: https://aframe.io/docs/1.0.0/introduction/, https://aframe.io/aframe-school/
* D3: https://d3js.org/, https://github.com/d3/d3/wiki, https://observablehq.com/@d3/learn-d3
* Bootstrap (ua flavor): http://uadigital.arizona.edu/ua-bootstrap/, https://getbootstrap.com/docs/4.4/getting-started/introduction/, https://www.w3schools.com/bootstrap/

Good luck!

## Terminology

At different points in the documentation I will refer to files by the following names. 

* Map pages
    * These refer to the html pages that have svg maps on them 
* Vr scenes
    * This refers to the html pages that contain a-frame scenes in them

## Hosting Questions
This section will cover information related to hosting options outside of github pages. Read this section if you are interested in running this on your own server.



## Standard Media Web Pages Wikis
Look into these Wiki articles if you are looking to:

* Change text within individual pages
* Update scalar vector graphics files
* Change structure of website
* Change layout of source files 
* Including more experience vr tabs to the selections
* Substituting video for audio in the current application


## Specific Technologies
These Wikis go into detail about the tools used to create the animations in the `student_experience`, and virtual reality scene pages. Read these if you are hoping to:

* Move icons in scenes to new locations
* Change the image that is used in the icon
* Update the look and feel of info icons
* Change default positions of scene cameras
* Changing user interactions with the map svgs
* Updating the animations


## File Structure

```
.
├── art_exhibit.html
├── _config.yml
├── index.html
├── map_page_styles.css
├── package.json
├── package-lock.json
├── README.md
├── resources
│   ├── Anthony_Aguilar_final
│   │   ├── 360_scene.jpg
│   │   ├── AJ Aguilar Audio.m4a
│   │   ├── Anthony_Aguilar.mp3
│   │   ├── headshot.jpg
│   │   ├── IMG_20200226_154356_00_124.insp
│   │   ├── info.png
│   │   ├── P1012690.JPG
│   │   ├── P1012695.JPG
│   │   ├── popout_0.html
│   │   ├── popout_1.html
│   │   └── scene.html
│   ├── art_exhibit
│   │   ├── artist_pictures
│   │   │   ├── 6x9_BIO5_art_collection_booklet_2019_FINAL.docx
│   │   │   ├── 6x9_BIO5_art_collection_booklet_2019_FINAL.pdf
│   │   │   ├── Barbara Rogers
│   │   │   │   ├── barbara rogers_clear day in the valleyjpg.jpg
│   │   │   │   ├── HothouseHybrids4.jpg
│   │   │   │   ├── OrdinaryMiracles1.png
│   │   │   │   ├── OrdinaryMiracles1.tif
│   │   │   │   └── P1010075.JPG
│   │   │   ├── Barry Entner
│   │   │   │   └── Barry Entner - Flora Loose Group Amethyst - Sculptured Glass - 2006 - 1MB.JPG
│   │   │   ├── David T Kessler
│   │   │   │   ├── cats_claw.png
│   │   │   │   ├── David T Kessler - Cat_s Claw Elegance - Acrylic on Aluminum - 2006 - PC - 12MB.png
│   │   │   │   ├── David T Kessler - Cat_s Claw Elegance - Acrylic on Aluminum - 2006 - PC - 12MB.tif
│   │   │   │   ├── David T Kessler - Undercut Elegance - Acrylic on Aluminum - 2006 - (PC) - 13MB.png
│   │   │   │   └── David T Kessler - Undercut Elegance - Acrylic on Aluminum - 2006 - (PC) - 13MB.tif
│   │   │   ├── Dorothy Arnold
│   │   │   │   ├── Dorothy O Arnold - Wedding in the Fog - Acrylic on Canvas - 1982 - 45MB.png
│   │   │   │   └── Dorothy O Arnold - Wedding in the Fog - Acrylic on Canvas - 1982 - 45MB.tif
│   │   │   ├── Emmi Whitehorse
│   │   │   │   ├── codon_sequence.jpg
│   │   │   │   ├── Emmi Whitehorse - Salmon Berry II B (diptych) - 2005 - 19MB.png
│   │   │   │   ├── Emmi Whitehorse - Salmon Berry II B (diptych) - 2005 - 19MB.tif
│   │   │   │   ├── emmi whitehorse water cure.jpg
│   │   │   │   ├── emmi whitehorse_water cure.jpg
│   │   │   │   ├── P1010085 (1).ORF
│   │   │   │   └── P1010085 (1).xmp
│   │   │   ├── Gregory West
│   │   │   │   ├── Gregory West - Diversity - Giclee Print - 1422KB.jpg
│   │   │   │   ├── Gregory West - Fiddlers Dream - Giclee Print - 1257KB.jpg
│   │   │   │   ├── Gregory West - Table Wax - Giclee Print - 1317KB.jpg
│   │   │   │   └── greg_west_offering.jpg
│   │   │   ├── Heather Green
│   │   │   │   ├── 1. revolution copy.jpg
│   │   │   │   ├── 2. life_s origins.jpg
│   │   │   │   ├── 3. extreme life.jpg
│   │   │   │   ├── 4. shaping evolution.jpg
│   │   │   │   ├── 5. living in the solar system.jpg
│   │   │   │   ├── 6. distant worlds.jpg
│   │   │   │   └── 7. who are we looking for.jpg
│   │   │   ├── Jackson Boelts
│   │   │   │   ├── jackson boelts DNA_Sequence_Red_Maize.jpg
│   │   │   │   ├── Jackson Boelts - Sequences Turf Grass II - 2006 - 13MB.png
│   │   │   │   └── Jackson Boelts - Sequences Turf Grass II - 2006 - 13MB.tif
│   │   │   ├── John Nelson
│   │   │   │   ├── el.jpg
│   │   │   │   ├── futuro.jpg
│   │   │   │   ├── John Randall Nelson - World of the Future - 114KB.gif
│   │   │   │   ├── o.jpg
│   │   │   │   ├── the.jpg
│   │   │   │   └── world o.jpg
│   │   │   ├── Maurice Sevigny
│   │   │   │   ├── maurice_sevigny.jpg
│   │   │   │   ├── maurice sevigny the biomarble series.jpg
│   │   │   │   ├── P1010078.ORF
│   │   │   │   └── P1010078.xmp
│   │   │   └── Michael Holcomb
│   │   │       ├── Michael Holcomb - New Map of Hope - Print - 2006 - 22MB.png
│   │   │       └── Michael Holcomb - New Map of Hope - Print - 2006 - 22MB.tif
│   │   ├── Barbara_Rogers_A_Clear_Day_In_The_Valley.html
│   │   ├── Barbara_Rogers_A_Clear_Day_In_The_Valley_popout.html
│   │   ├── Barbara_Rogers_Hothouse_hyrbids.html
│   │   ├── Barbara_Rogers_Hothouse_hyrbids_popout.html
│   │   ├── Barbara_Rogers_Ordinary_Miracles.html
│   │   ├── Barbara_Rogers_Ordinary_Miracles_popout.html
│   │   ├── Barry_Entner_Flora_Loose_Group.html
│   │   ├── Barry_Entner_Flora_Loose_Group_popout.html
│   │   ├── david_kessler_popout.html
│   │   ├── David_T_Kessler_Cats_Claw_Elegance.html
│   │   ├── David_T_Kessler_Cats_Claw_Elegance_popout.html
│   │   ├── David_T_Kessler_Undercut_Elegance.html
│   │   ├── David_T_Kessler_Undercut_Elegance_popout.html
│   │   ├── DB5-V art tour
│   │   │   ├── insta-360
│   │   │   │   ├── barbara-rogers-clearday.jpg
│   │   │   │   ├── barbara-rogers-hothousehybrids.jpg
│   │   │   │   ├── david_kessler_undercut_excellence.jpg
│   │   │   │   ├── emmi-whitehorse-condonsequence.jpg
│   │   │   │   ├── emmi-whitehorse-salmonberry.jpg
│   │   │   │   ├── emmi-whitehorse-watercure.jpg
│   │   │   │   ├── entner_flora_loose_group.jpg
│   │   │   │   ├── IMG_20191104_151102_00_001.jpg
│   │   │   │   ├── IMG_20191104_151231_00_004.jpg
│   │   │   │   ├── IMG_20191104_151639_00_008.jpg
│   │   │   │   ├── IMG_20191104_152305_00_020.jpg
│   │   │   │   ├── IMG_20191104_152433_00_024.jpg
│   │   │   │   └── JacksonBoelts_red_maize.jpg
│   │   │   └── popouts
│   │   │       ├── david_t_kessler.html
│   │   │       ├── david_t_kessler.js
│   │   │       └── lomax_eddie.html
│   │   ├── Emily_whitehorse_condon_sequence.html
│   │   ├── Emmi_whitehorse_codon_sequence.html
│   │   ├── Emmi_whitehorse_condon_sequence.html
│   │   ├── Emmi_Whitehorse_Condon_Sequence.html
│   │   ├── Emmi_Whitehorse_Condon_Sequence_popout.html
│   │   ├── Emmi_Whitehorse_Salmon_Berry_II.html
│   │   ├── Emmi_Whitehorse_Salmon_Berry_II_popout.html
│   │   ├── Emmi_Whitehorse_Water_Cure.html
│   │   ├── Emmi_Whitehorse_Water_Cure_popout.html
│   │   ├── Heather_Green_Living_Cosmos.html
│   │   ├── Heather_Green_Living_Cosmos_popout.html
│   │   ├── info.png
│   │   ├── Jackson_Boelts_DNA_Sequence_red_maize.html
│   │   ├── Jackson_Boelts_DNA_Sequence_red_maize_popout.html
│   │   ├── Maurice_J._Sevigny_The_Biomarble_Series.html
│   │   ├── Maurice_J._Sevigny_The_Biomarble_Series_popout.html
│   │   ├── Maurice_sevigny_biomarbles_popout.html
│   │   ├── Michael_Comb_New_Map_of_Hope.html
│   │   ├── Michael_Comb_New_Map_of_Hope_popout.html
│   │   ├── Michael_Holcomb_New_Map_of_Hope_popout.html
│   │   └── Michael_Holcomb_popout.html
│   ├── art_of_BIO5.pdf
│   ├── Art Tour instructions.m4a
│   ├── Art Tour instructions.mp3
│   ├── audio_icon.svg
│   ├── BIO5 Intro.m4a
│   ├── BIO5 Intro.mp3
│   ├── brand_icons
│   │   ├── __MACOSX
│   │   │   ├── ua-brand-icons
│   │   │   │   ├── demo-files
│   │   │   │   ├── ie7
│   │   │   │   └── ua-brand-icons-image-files
│   │   │   │       └── sprites
│   │   │   └── ua-brand-icons-image-files
│   │   │       └── sprites
│   │   ├── ua-brand-icons
│   │   │   ├── demo-files
│   │   │   │   ├── demo.css
│   │   │   │   └── demo.js
│   │   │   ├── demo.html
│   │   │   ├── ie7
│   │   │   │   ├── ie7.css
│   │   │   │   └── ie7.js
│   │   │   ├── index.html
│   │   │   ├── style.css
│   │   │   ├── ua-brand-icons.css
│   │   │   └── ua-brand-icons-image-files
│   │   │       ├── sprites
│   │   │       │   ├── sprites.css
│   │   │       │   └── sprites.html
│   │   │       └── SVG
│   │   │           ├── up-left-arrow.svg
│   │   │           └── x.svg
│   │   └── ua-brand-icons-image-files
│   │       ├── sprites
│   │       │   ├── sprites.css
│   │       │   └── sprites.html
│   │       └── ua_block_rgb_4.svg
│   ├── Brittany_Uhlorn_final
│   │   ├── 360_scene.jpg
│   │   ├── Brittany Info Button Photo Text.docx
│   │   ├── Brittany Uhlorn Audio.mp3
│   │   ├── Brittany_Uhlorn.mp3
│   │   ├── headshot.jpg
│   │   ├── IMG_20200221_102824_00_093.insp
│   │   ├── info.png
│   │   ├── P1012640.JPG
│   │   ├── P1012647.JPG
│   │   ├── popout_0.html
│   │   ├── popout_1.html
│   │   └── scene.html
│   ├── credit_logo.png
│   ├── github_icons
│   │   ├── GitHub-Mark-120px-plus.png
│   │   ├── GitHub-Mark-32px.png
│   │   ├── GitHub-Mark-64px.png
│   │   ├── GitHub-Mark-Light-120px-plus.png
│   │   ├── GitHub-Mark-Light-32px.png
│   │   └── GitHub-Mark-Light-64px.png
│   ├── icon_facebook.png
│   ├── icon_linkedin.png
│   ├── icon_twitter.png
│   ├── Logan_Beers_final
│   │   ├── 360_scene.jpg
│   │   ├── headshot.jpg
│   │   ├── IMG_20200221_124812_00_104.insp
│   │   ├── info.png
│   │   ├── Logan_Beers.m4a
│   │   ├── Logan_Beers.mp3
│   │   ├── Logan Info Button Photo Text.docx
│   │   ├── P1012657.JPG
│   │   ├── P1012680.JPG
│   │   ├── popout_0.html
│   │   ├── popout_1.html
│   │   └── scene.html
│   ├── logo_backup.png
│   ├── logo.png
│   ├── __MACOSX
│   │   └── ua-brand-icons
│   │       ├── demo-files
│   │       ├── fonts
│   │       ├── ie7
│   │       └── ua-brand-icons-image-files
│   │           ├── PNG
│   │           ├── sprites
│   │           └── SVG
│   ├── map_reference.png
│   ├── Marissa Introduction & Navigation Instructions Combined .mp3
│   ├── milo
│   │   ├── MiloOT-BlackIta.otf
│   │   ├── MiloOT-Black.otf
│   │   ├── MiloOT-BoldIta.otf
│   │   ├── MiloOT-Bold.otf
│   │   ├── MiloOT-ExligIta.otf
│   │   ├── MiloOT-Exlig.otf
│   │   ├── MiloOT-Ita.otf
│   │   ├── MiloOT-LightIta.otf
│   │   ├── MiloOT-Light.otf
│   │   ├── MiloOT-MediIta.otf
│   │   ├── MiloOT-Medi.otf
│   │   ├── MiloOT.otf
│   │   ├── MiloOT-TextIta.otf
│   │   ├── MiloOT-Text.otf
│   │   ├── MiloOT-ThinIta.otf
│   │   ├── MiloOT-Thin.otf
│   │   ├── MiloOT-XboldIta.otf
│   │   └── MiloOT-Xbold.otf
│   ├── moveicon.png
│   ├── Navigation Instructions.mp3
│   ├── newest_floormaps
│   │   ├── NEW_keating_floor_maps_01_2020_floor_1_art_track.svg
│   │   ├── NEW_keating_floor_maps_01_2020_floor_2_art_track.svg
│   │   ├── NEW_keating_floor_maps_01_2020_floor_3_art_track.svg
│   │   └── NEW_keating_floor_maps_01_2020_floor_4_art_track.svg
│   ├── process_yml_to_html.py
│   ├── rt_dv_logo.png
│   ├── Ryan_Hunt_final
│   │   ├── 360_scene.jpg
│   │   ├── headshot.jpg
│   │   ├── IMG_20200214_151950_00_086.insp
│   │   ├── info.png
│   │   ├── P1012498.JPG
│   │   ├── P1012503.JPG
│   │   ├── popout_0.html
│   │   ├── popout_1.html
│   │   ├── Ryan_Hunt.mp3
│   │   └── scene.html
│   ├── tri_map.svg
│   └── ua-brand-icons
│       ├── demo-files
│       │   ├── demo.css
│       │   └── demo.js
│       ├── demo.html
│       ├── fonts
│       │   ├── ua-brand-symbols.eot
│       │   ├── ua-brand-symbols.svg
│       │   ├── ua-brand-symbols.ttf
│       │   └── ua-brand-symbols.woff
│       ├── ie7
│       │   ├── ie7.css
│       │   └── ie7.js
│       ├── index.html
│       ├── README.md
│       ├── Read Me.txt
│       ├── selection.json
│       ├── style.css
│       ├── ua-brand-icons.css
│       └── ua-brand-icons-image-files
│           ├── PNG
│           │   ├── alumni.png
│           │   ├── athletics.png
│           │   ├── az-index.png
│           │   ├── bookmark.png
│           │   ├── bottom-corner.png
│           │   ├── bottom-left-corner.png
│           │   ├── bottom-right-corner.png
│           │   ├── calendar.png
│           │   ├── campus-map.png
│           │   ├── checklist.png
│           │   ├── checkmark.png
│           │   ├── directory.png
│           │   ├── document.png
│           │   ├── down-arrow.png
│           │   ├── down-left-arrow.png
│           │   ├── down-left-point.png
│           │   ├── download.png
│           │   ├── down-point.png
│           │   ├── down-right-arrow.png
│           │   ├── down-right-point.png
│           │   ├── email.png
│           │   ├── facebook.png
│           │   ├── fast-forward.png
│           │   ├── feedback.png
│           │   ├── foursquare.png
│           │   ├── grip.png
│           │   ├── instagram.png
│           │   ├── left-arrow.png
│           │   ├── left-corner.png
│           │   ├── left-point.png
│           │   ├── linkedin.png
│           │   ├── link.png
│           │   ├── maximize.png
│           │   ├── minimize.png
│           │   ├── minus.png
│           │   ├── news.png
│           │   ├── pause.png
│           │   ├── pinterest.png
│           │   ├── plus.png
│           │   ├── print.png
│           │   ├── refresh.png
│           │   ├── rewind.png
│           │   ├── right-arrow.png
│           │   ├── right-corner.png
│           │   ├── right-point.png
│           │   ├── rss.png
│           │   ├── search.png
│           │   ├── spring-fling.png
│           │   ├── stop.png
│           │   ├── top-corner.png
│           │   ├── top-left-corner.png
│           │   ├── top-right-corner.png
│           │   ├── tour.png
│           │   ├── twitter.png
│           │   ├── uaccess.png
│           │   ├── ua-mobile.png
│           │   ├── uasavvy.png
│           │   ├── unbookmark.png
│           │   ├── up-arrow.png
│           │   ├── up-left-arrow.png
│           │   ├── up-left-point.png
│           │   ├── upload.png
│           │   ├── up-point.png
│           │   ├── up-right-arrow.png
│           │   ├── up-right-point.png
│           │   ├── video.png
│           │   ├── weather.png
│           │   ├── x.png
│           │   └── youtube.png
│           ├── sprites
│           │   ├── sprites.css
│           │   ├── sprites.html
│           │   ├── sprites.png
│           │   └── sprites.svg
│           └── SVG
│               ├── alumni.svg
│               ├── athletics.svg
│               ├── az-index.svg
│               ├── bookmark.svg
│               ├── bottom-corner.svg
│               ├── bottom-left-corner.svg
│               ├── bottom-right-corner.svg
│               ├── calendar.svg
│               ├── campus-map.svg
│               ├── checklist.svg
│               ├── checkmark.svg
│               ├── directory.svg
│               ├── document.svg
│               ├── down-arrow.svg
│               ├── down-left-arrow.svg
│               ├── down-left-point.svg
│               ├── download.svg
│               ├── down-point.svg
│               ├── down-right-arrow.svg
│               ├── down-right-point.svg
│               ├── email.svg
│               ├── facebook.svg
│               ├── fast-forward.svg
│               ├── feedback.svg
│               ├── foursquare.svg
│               ├── grip.svg
│               ├── instagram.svg
│               ├── left-arrow.svg
│               ├── left-corner.svg
│               ├── left-point.svg
│               ├── linkedin.svg
│               ├── link.svg
│               ├── maximize.svg
│               ├── minimize.svg
│               ├── minus.svg
│               ├── news.svg
│               ├── pause.svg
│               ├── pinterest.svg
│               ├── plus.svg
│               ├── print.svg
│               ├── refresh.svg
│               ├── rewind.svg
│               ├── right-arrow.svg
│               ├── right-corner.svg
│               ├── right-point.svg
│               ├── rss.svg
│               ├── search.svg
│               ├── spring-fling.svg
│               ├── stop.svg
│               ├── top-corner.svg
│               ├── top-left-corner.svg
│               ├── top-right-corner.svg
│               ├── tour.svg
│               ├── twitter.svg
│               ├── uaccess.svg
│               ├── ua-mobile.svg
│               ├── uasavvy.svg
│               ├── unbookmark.svg
│               ├── up-arrow.svg
│               ├── up-left-arrow.svg
│               ├── up-left-point.svg
│               ├── upload.svg
│               ├── up-point.svg
│               ├── up-right-arrow.svg
│               ├── up-right-point.svg
│               ├── video.svg
│               ├── weather.svg
│               ├── x.svg
│               └── youtube.svg
├── src
│   ├── art_exhibit.js
│   ├── index.js
│   └── student_experience.js
├── student_experience.html
└── style.css

59 directories, 374 files
```
