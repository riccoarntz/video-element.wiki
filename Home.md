## Constructing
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


## Set video source
```typescript 
videoPlayer.setSrc({
   src: 'static/video.mp4',
}).then(() => {
   // loaded or ready
   videoPlayer.play();

   videoPlayer.getDuration().then(value => {
     duration = value;
   });
});
```
