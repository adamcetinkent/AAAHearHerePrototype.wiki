# Adam's Log
---
## 08/01/2018

Well, needless to say it has been a while! (and that I let this Wiki page slip quite early into the project...)

Booted up the Linux partition on the laptop and had to endure a lot of apt-get updates to even have Android Studio and VirtualBox up and running again. Then all of the Facebook, Google and Spotify APIs had to be updated and the app had to made compatible.

The largest change was the discovery that Spotify now requires OAUTH for all API requests, necessitating a new level of authorisation with a token from their server, and a check that the token is valid before all API requests made by the program. Luckily, this was the right size of problem for me to spend a day elbows deep in the guts of my app again and remember how all of it works. I now have a stable build to present to any potential employers (or investors, maybe?)

So, at some level, Hear Here is alive again!

---

## 20/02/2016

Read about services in HFAD - potentially useful stuff, to be sure, but how best to implement it?

* Added MediaPlayer playback ability to stream 30s clip from Spotify! (although InfoWindows are not interactive - need a UI solution to this!)
* Added non-posting route into MapsActivity

### Week #2 in Review (15/02/2016-20/02/2016)

A productive week, more learning through the book than actual development on the project. Met with the Imperial team and got some good advice, and quite possibly a partner over a few drinks.

Having a back-end, no matter how incredibly shit it is right now, is huge. Comms and DB management are now part of the system, and all of the complexities of those (and SECURITY) will become bigger issues sooner than later. It will certainly become necessary to think of the ways of implementing the posts, and how to query the database to retrieve them (Dan's quadtree idea might well be a productive path, with a NoSQL database of some kind?).

Being able to play the songs through the phone is a big step - if not programmatically then at least in terms of convincing people of the merits of the idea.

---
## 19/02/2016

Spent most of the week thus far reading Head-First Android Development and creating a (rudimentary!!!) Ruby on Rails Ubuntu Server on VirtualBox.

* Added async tasks to communicate with backend server
* Can post new tracks to the database (with fixed message & user_id for now)
* Map populated from database
* Map markers are now displayed with a custom adapter allowing for a dynamically downloaded image and track info (by passing the objects into the Marker as JSON "title" and "snippet, then displaying their fields on the far side!)

---
## 12/02/2016

* Started reading Head-First Android Development
    Actions seem interesting - is there a way to share directly from Spotify to Here Here?
* Got Facebook login working

### Week #1 in Review (08/02/2016-12/02/2016)

Good first week, all told. From scratch, have an app which can log in to both Facebook and Google (although only in a very superficial capacity), search Spotify for tracks, returning the results along with downloaded artwork, then place a marker on a Google Maps instance at my current location. 

Might be at the point where I need to start developing a back-end for communication headaches and database querying, although maybe reading more book and getting a better understanding of the demands of Android would be preferable in the short term. Exciting, productive times, though!

---
## 11/02/2016

* Spent ages wrestling with Gradle but now have Google Sign In working

---
## 10/02/2016

* Added bitmap memory to search results, so each image is downloaded only once
* Made JSON parsing entirely(?) unhacky with generic templates
* Changed search from artist to track (with album art)
* Created markers on Google Maps at last known location

---
## 09/02/2016

* Set up Android Studio on laptop (and figured out USB connection to phone)
* Found hacky parsing strategy for JSON search results
* Made SearchView accessible through action bar
* Added CustomListAdapter to show artist & delayed download of images from web!

### TODO:
* Google Maps markers
* Search for tracks (option to do either artist or track)
* Save images so continuous downloading unnecessary

### Longer term TODO:
* Link to Google/Facebook/Spotify accounts? (_Google done 11/02/2016; Facebook done 12/02/2016_)

---
## 08/02/2016

* Installed Ubuntu on laptop
* Got Google Maps API Key
* Got Spotify API Key
* Created really dumb first app which can send Spotify a dummy artist ("Leon Bridges") search request and get the resulting JSON as a string
* Created Google Maps activity with API
* Ordered book to teach me how actual Android works

### TODO:
* Install Android Studio on laptop (_done 09/02/2016_)
* Download images for album art (_done 09/02/2016_)
* Create new markers on Google Maps (_done 10/02/2016_)

### Longer Term TODO:
* Work out how to have a server back end with database (choose Node.js or Ruby?)
* Figure out program flow
* Figure out notifications