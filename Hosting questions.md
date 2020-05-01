It is not a complicated process to move or rehost the virtual reality tour. The entire VRTour is a static webpage, and therefore if the entire structure remains composed then all the relative links in the source will work. Therefore all that is necessary to rehost this project is a server able to serve the html files, and all the necessary functionality will follow suit. 

This is evident in the process of developing using this tool. If we clone the repo into a directory in our machine

```
git clone git@github.com:DevinBayly/VRTourDev.git
```

Go into that directory

```
cd VRTourDev
```
Then start a basic python server, or the hot reloading `reload` server from npm (needs `npm install` run first)

```
python -m http.server
```

You will have your hosted version of the site.