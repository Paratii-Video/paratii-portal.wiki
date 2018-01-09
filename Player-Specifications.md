# The embeddable Player:

(the graphical design is here: https://github.com/Paratii-Video/paratii-mediaplayer/issues/13)

The media player has the following functionality:

   - can play a given video
   - discovery is limited to 6 suggestions (no playlists, no search - these will be on the web site)
   - it has a wallet, but the wallet is handled mostly transparently (no transaction history, no sending, we show only total values - any complex operations --> site)
   - it will need some UI modals to show errors and resolve errors ("wallet found", "you got no money", "no ipfs peers found"). 
   - A user needs to be able to log in, log out
   - _Perhaps_ also account creation stuff
   - _Perhaps_ also "buy Video" functionality

## UX



 - A user will always arrive at a specific video, on `play/{videoId}`, and see a screen roughly like this one: **[img that I cannot upload somehow](https://files.gitter.im/felipegaucho/nCyg/Screen-Shot-2017-12-07-at-1.56.15-PM.png)**. When the video is paused/loading, we see:
   - title, owner, description
   - likes, dislikes and number of views
   - some discreet statistics about wallet and p2p state, namely:
       - balance in PTI
       - number of connected peers
       - total uploaded/downloaded
       - download speed
   - play, pause, volume, progress slider 
   - full-screen button
   - a "gears" icon, which, after clickling, will show video-specific settings (available resolutsion, perhaps other things as well)
   - a "coins" icon, which, after clicking, shows some information about your wallet. It will show 
     - balance, 
     - your eth address, 
     - your account name if you are registered, or a "create an account" link that will open a modal (in the iframe)
     - a link to your wallet on the paratii web site (where you can see transaction history and do usual operations)
     - a "backup" link that, when clicked, opens a modal showing you the seed of the wallet
   - a sharing button (with the current sharing optons)
   
 - the anonymous navigation/login process will be as in the current player: on the first visit, an anonymous wallet will be created transparently, the user gets the opportunity to create an account and/or login. 
 - when the video has ended, 6 suggestions are shown for further viewing.
 - create account flow is much like the actual one: a simple form where you can provide an email, choose a password and user name *JG: I propose ot leave it at that, and delegate the user to the site for editing the profile, uploading an image, and more complex stuff*
 - if a video is for sale, clicking on "buy video" will just show a confirmation dialog with the price (no password asked - the wallet is already unlocked)
 - Notifications when something goes wrong or is finished (no balacne, no connection, payment received, ...)

  
