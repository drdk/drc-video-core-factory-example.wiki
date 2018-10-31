# drc-video-core elements VideoPlayer implementation for react applications.

## *Elements code example:* [link to example project](https://github.com/drdk/ElementsVideoPlayerExample)
```
import { VideoPlayer } from '@dr/elements';

class MyApp extends Component {
  constructor(props) {
    super(props);
  }

  render() {
    return (
      <div>
        <VideoPlayer
          resource="urn:dr:mu:programcard:5a78b748a11f9f171cc3bfcb"
        </div>
    );
  }
}


```

# Options
## Required Props:  
### one of either:  "resource", "bundleResource", or "channel"

## Elements(Reactjs) Specific options, passed as props to the VideoPlayer component.
|Option             |Value       |Default|Description
|:------------------|:-----------|:-----------|:-----------|
|`channel`    |String         | none    | A live channel-slug.
|`resource`   |String or Array| none    | A programcard slug or urn. Or an array thereof.
|`bundleResource`    |String         | none    | A mu-online cliplist slug or urn.
|`articleBingingTags`    |Array         | none    | Providing an array of section tags, a cliplist will be formed below the player. The programcards will come from Mimer, and the tags will be used to search for related video articles in the same section or generally on drupal articles with video elements (if an empty array is provided). 
|`autoplay`   |Boolean         | false    | If true, media playback will attempt to autoplay.
|`offset`     |integer | none    | the video will start x seconds into the playback, where x is the "startOffset".
|`onReady`    |function         | none    | attaches an event handler to the player event.
|`onPlay`    |function         | none    | attaches an event handler to the player event.
|`onPause`    |function        | none    | attaches an event handler to the player event.
|`onTimeupdated`    |function         | none    | attaches an event handler to the player event.
|`onEnded`    |function         | none    | attaches an event handler to the player event.


## Player interactions:  
## **React/Elements: how to interact with the player**  
**Here's a list of functionality that can be accessed via the VideoPlayer ref:**  
**NB: these functions cant be called untill the "ready" event has been triggered.**  

|Name |input|Description  
|:------------------|:-----------|:-----------|
|`play`      |none | starts playback of video.  
|`pause`      |none | pauses the video element  
|`seek`      |number | seeks to the number of seconds into the stream.  
|`duration`      |none | returns the length of the stream in seconds  
|`currentTime`      |none | returns how many seconds into the stream, media has played.  

**Events that can be listened to by passing the following functions**  

|propname |input|Description  
|:------------------|:-----------|:-----------|
|`onReady`      |`()=>{}` | triggered once the videojs player is ready to playback.  
|`onPlay`       |`()=>{}` | triggered when the player transitions from paused to playing,  
|`onPause`      |`()=>{}` | triggered when the player transitions from playing to paused, or playing to ended.  
|`onTimeupdate` |`(seconds)=>{}` | triggered every few milliseconds during playback.  
|`onEnded`      |`()=>{}` | triggered when the program reaches its end.  

*Elements code example:* [link to example project](https://github.com/drdk/ElementsVideoPlayerExample)
```
import {VideoPlayer} from "@dr/elements";

// 
class MyApp extends Component {
  onReadyListener() {
    // access the player actions once the players ready event has been thrown.
    const actions = this.playaRef.current.playerActions;
    actions.pause();
    actions.duration());
    actions.currentTime());
    actions.seek(300);
    actions.play();
  }
  onPlayListener() {
    console.log("play");
  }
  onPauseListener() {
    console.log("pause!");
  }
  onTimeupdateListener(position) {
    console.log("timeupdate!", position);
  }
  onEndedListener() {
    console.log("ended");
  }

  render() {
    var options = {
        slug: "taet-pa-sandheden-med-jonatan-spang-9-2",
        onPlay: onPlayListener,
        onPause: onPauseListener,
        onTimeupdate: onTimeupdateListener,
        onEnded: onEndedListener
    }
    return (
      <div>
        <VideoPlayer {...options} />
        This text should not jump when player is loaded
      </div>
    );
  }
}


```

