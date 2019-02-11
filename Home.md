# Constructing
`constructor(container: HTMLElement, options?: IVideoElementOptions)`

```typescript 
const videoPlayer = new VideoElement(<HTMLElement>element.querySelector('.js-player'), {
   preloadWithXHR: true,
   loop: false,
   muted: true,
   playsInline: true,
   preloadAttribute: VideoPreloadValue.NONE
   requireClickListener: true,
});
```

## IVideoElementOptions
* `preloadWithXHR`: [`true/false`], will preload the video completely with a XHR-request and stores the `blob` in a variable in case it's requested a 2nd time later.
* `playsInline`: [`true/false`], allows the video-player to play inline
* `loop`: [`true/false`], allows the player to loop
* `muted`: [`true/false`], allows the player to muted
* `preloadAttribute`: [`VideoPreloadValue.AUTO`, `VideoPreloadValue.META_DATA`, `VideoPreloadValue.NONE`], allows the player to use the native/default html5 preload attribute.
* `requireClickListener`: [`true/false`], fix/workaround for autoplaying a video with sound. This will attach a click-listener to the `window` which will do a `play` and `pause` directly. After this click is catched we can auto-play/call the play-method directly to any video-source within this instance.

# Set a video source
the `setSrc` method is resolved when the video is fully preloaded(`preloadWithXHR`), or when it's native `canplay` event is triggered.
```typescript 
videoPlayer.setSrc({
   src: 'static/video.mp4',
}, false).then(() => {
   // loaded or ready
   videoPlayer.play();

   videoPlayer.getDuration().then(value => {
     duration = value;
   });
});
```

# Methods
* `setSrc(video: IVideo, preloadWithXHR: boolean)`: `Promise<void>`: Method is resolved when the video is fully preloaded(`preloadWithXHR`), or when it's native `canplay` event is triggered.
* `getDuration`: `Promise<number>`: Sometimes the duration method is called too soon for the API and it returns `NaN`. This method is a work-around that will run an interval until the API is ready for returning it's actual duration. Once this method is called after setting a new `src`, you can call the native `duration` method again.
* `replay`: `void`: Will restart the video at a currentTime of `0`.
* `togglePlay`: `void`: Will toggle the play/pause state.
* `progress(number)`: `void`: allows a number between `[0-1]`.
* `dispose`: `void`: disposes.

# Enums
## VideoPreloadValue
* `AUTO`: auto
* `META_DATA`: metadata
* `NONE`: none,

