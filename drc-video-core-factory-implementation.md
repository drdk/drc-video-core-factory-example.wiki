# drc-video-core factory implementation for ordinary javascript applications.  
## Factory.getPlayer implementation [link to an example project](https://github.com/drdk/drc-video-core-factory-example)

*Ondemand example:*
```
var playerFactory = require("@dr/drc-video-core").PlayerFactory;

/* OnDemand Video Player */
var videoElement = document.getElementById('video-player');

var options = {
    videoElement: videoElement,
    slug: "kyst-til-kyst-iii-limfjorden-oest-6-8"
};

playerFactory.getPlayer(options, function(player) {
    console.log("use the player object");
    player.on("play", function(evt){
        console.log("play was called");
    });
    player.play();
});
```

*Live example:*
```
var playerFactory = require("@dr/drc-video-core").PlayerFactory;

/* OnDemand Video Player */
var videoElement = document.getElementById('video-player');

var options = {
    videoElement: videoElement,
    channel: dr1
};

playerFactory.getPlayer(options, function(player) {
    console.log("use the player object");
    player.on("play", function(evt){
        console.log("play was called");
    });
    player.play();
});
```
# Options

## Factory implementation options.
Required options:  
videoElement (for non react applications)  
and one of either: slug, channel, clipListSlug or muClassicResource.

### Feature Options  
|Option             |Value       |Default|Description
|:------------------|:-----------|:-----------|:-----------|
|`videoElement`    |Html Div    | none       | the div in which to render the player.
|`slug`            |String or Array| none    | A programcard slug or urn. Or an array thereof.
|`channel`         |String         | none    | A live channel-slug.
|`startOffset`     |integer | none    | the video will start x seconds into the playback, where x is the "startOffset". if using enableHashCodes, then timecodes will override the startOffset.
|`clipListSlug`    |String         | none     | Creates a player with a cliplist component, from a mu-online cliplist.
|`enableHashCodes` |Boolean        | false   | Enables hash options for autoplay and seek-to timecode. example: #!/10:18,autoplay=true : default: false
|`useDrtvSender`   |Boolean        | false   | Uses the drtv chromecast sender for casting : default: false.
|`useBinging`      |Boolean        | false   | Enables DRTV binging: default: false
|`articleBingingTags` |Array         | none     | Takes an array of strings or an empty array, corresponding to the site-tags used to search through related clips from articles in the same news section. Combined with a slug, it will create a player with a cliplist component that shows videos from the same article section (fallback to any video articles in drupal).
|`autoplay`         |Boolean         | false    | When true, will attempt to autoplay video on pageload.
|`muClassicResource` |String, url | none | fetches the data from the url, and initializes the player for the given program. The data at the endpoint must conform the the mu/ProgramCard/expanded data structure, for this option to work. Warning: doesn't work with all other options.

### Design Override options  
|option|value|Default|description  
|:------------------|:-----------|:-----------|:-----------|
|`overridePosterText`      |String        | "se program"   |Overrides the playbutton text. (empty string will remove text)
|`overrideTitleText`      |String        | the programcard title   |Overrides the title text. (empty string will remove text)
|`overridePosterTextColor`      |String        | "#FFD400"   |Overrides poster text colors.
|`overrideBigPlayButtonColor`      |String        | "#FFD400"   |Overrides button background-color.
|`overridePosterImageUri`      |String        | null   |Overrides the player poster image-uri.

## Player interactions:  
interacting with the player is similar to the way you interact with any [*html or audio element*](https://www.w3schools.com/tags/ref_av_dom.asp) also [videojs](http://docs.videojs.com/docs/api/player.html) adds further functionality that can be used.  
Make sure you use the props to change video source and options already exposed in the player options above,  
since there is already alot of configuration done to the videojs element in order to ensure playback and the functionality of player features, it is recommended that you test any solution thoroughly that uses the videojs options which impacts playback significantly (messing with subtitles or streams).

**Turning the player on/off:**   
If you need to hide the player temporarily.
```
playerFactory.getPlayer(options, function(player) {
    console.log("use the player object");
    player.drc.turnOff()
    player.drc.turnOn({starttime: 10}) // starts the video 10 seconds in
});
```
Will unmount/remove the player's video component, and reinstantiate it with the same options when turned back on.  
optionally overriding the starttime (by seeking upon start) to the selected number seconds.  
This is used in DRTV when starting/stopping the chromecast initialization.
  
the player object is returned via the cb property given to either the videoplayer component in elements, or the options object when using the factory method.


