# Adam's Log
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