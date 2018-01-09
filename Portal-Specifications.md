* The portal is a youtube-like portal [[https://www.youtube.com]] and will give access to all Paratii-functionality, which includes:
  * Discovery (searching for videos and playlists)
  * Playing of videos
  * Upload of videos, editing information on videos, organize videos in playlists
  * Editing of profile information
  * Wallet functionality (see balances, send and receive PTI,transaction history)
  * Explanations of Paratii 
* In a first iteration [[https://github.com/Paratii-Video/wiki/wiki/Roadmap:-January-2018]] we will focus on upload and embedding the player
* We do not know, in this stage, exactly all functinoality and flows of the portal. The design should therefore be a bit generic and flexible.
* The Design of the UX should specify 
  * General make-up of the page (*perhaps follow youtube's model: a fixed bar on top with a search box, a link to profile info, a link to upload page; a side bar on the left (for wide screens) with a list of playlist and discovery links*)
  * Specifications of color schema, fonts, widgets
  * Design of  upload page (similar to https://www.youtube.com/upload)
  * Design of a profile page
  * A way of showing notifications to the user (such as "connectino lost" or "upload was succesful"
* The upload flow is described here: [[Portal-Specs:-Upload-Tool]]
 
---------------------------
**The following is a detailed proposal - open for discussion**
References:
 * https://www.youtube.com/
 * https://vimeo.com/search?q=goa+trance
 * https://www.dailymotion.com/
 * https://p.w3layouts.com/demos/my_play/web/
 * http://preview.themeforest.net/item/videostories-responsive-video-wordpress-theme-for-marketers/full_screen_preview/20828897
 * https://player.paratii.video/
 * https://netflix.com

Notes:
 * ** I marked with a (*) all items that are probably not going to be included in the january sprint, but could be added later**
 * I marked things I am not so sure about with (?)
 * I'll use the term "channel", "playlist" interchangeably. These could be playlist created by users ("my favorite videos of 2017"), playlist created from a category ("surfing vids") or from a user ("Toddy's vids"), but also automatically generated selections ("recently added", "recommended for you")

## General Page Layout

* Each page has a bar on top with:

  - paratii logo
  - (*) hamburger to open side menu
  - search bar
  - if the user is logged in, a profile icon that links to profile page, a link to log in otherwise
  - link to upload
  - [space/possibility to add other links/icons at a later stage]

* Preview widgets. These are used all over the site, are always the same (?), and show a screenshot of the video, the title, owner (?), duration, optionally a price. 

## Landing Page

The landing page is a basic discovery page. 
 - It shows a list of selected videos, divided into categories, following the YT/Netflix logic: the screen is divided into horizonal areas. Each horizonal area has the title of a channel ("Recommended", "Surfers", "Toddy!"), with, below the title, between 3 and 6 (or 12?)  previews to videos from that channel (depending on the screen width)
 - It seems common usage (vimeo,netflix,yt) to have a carroussel for each channel
 - (*) the landing page has a side bar with more discovery options (subscriptions, your playlists, etc) 
 - (*) This page has infinite scroll (?)

## Search results and Channels

 - `/results?qry=molloy` The page with search results is similar to the home page: a grid of video previews, except that there is no subdivision into channels
 - `/channel/xadfauh` A channel page. In a first iteration, this is a very simple page: a title and a description, then a grid of videos
## Player Page
  
 - `/play/video-id`
 - this page shows the video player in a large format, which is the main focus
 - it shows title and description, uploader, and other information
 - there is space for previews of related videos

(Personally, I like the Vimeo https://vimeo.com/15266890 better than the YT (https://www.youtube.com/watch?v=aMWa2DLEcIw&list=PLXxCL-g0MmtH1uvaIHLS_MG8wWFjwcCsd) 

## Upload Page

[still to be written]

  - The upload page shows an area where you can drag your video files
  - 

## Player page





