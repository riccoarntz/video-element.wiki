# constructing

`    this.videoPlayer = new VideoElement(<HTMLElement>element.querySelector('.js-player'), {`
      `preloadWithXHR: true,`
      `loop: false,`
      `muted: true,`
      `playsInline: true,`
      `preloadAttribute: VideoPreloadValue.NONE`
      `requireClickListener: true,`
    `});`


# set source
`this.videoPlayer`
      `.setSrc({`
        `src: 'static/video.mp4',`
      `})`
      `.then(() => {`
 
        `this.videoPlayer.play();`

        `this.videoPlayer.getDuration().then(value => {`
          `duration = value;`
        `});`
      `});`
