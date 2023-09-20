# PR for sellular.com

Also please review the PRs to this branch.
- Modules
   1. {{PR}}
- Console - Related
   1. {{PR}}

### Preview


https://github.com/NaveenPantra/call-recording-waveform/assets/26146760/49f9ce49-59e7-4d56-94ed-5c9767795fd0




# DomAudioPlayer

- We are moving from wave surfer audio player APIs to our own in-house audio player using HTML5 audio element.
- Currently, if the audio file size is bigger _(i.e. Duration of call/voicemail is more than 1 minute)_. wave surfer will download the entire audio file first. Until the audio is downloaded user can't interact with the player.
- In future, we might have to give functionality for the user to add comments at a particular time offset and may want to open the comment automatically when the cursor/play-head is in the proximity of the comment.

> POC - https://github.com/NaveenPantra/call-recording-waveform

### Component design - _Compound components_

#### Individual Components
  - CurrentTime
    - ```JSX
      const CurrentTime = () => {...}
      ```
  - TotalDuration
    - ```JSX
      const TotalDuration = () => {...}
      ```
  - Volume
    - ```JSX
      const Volume = () => {...}
      ```
  - SeekMinus10S
    - ```JSX
      const SeekMinus10S = () => {...}
      ```
  - PlaybackSpeed
    - ```JSX
      const PlaybackSpeed = () => {...}
      ```
  - PlayPauseButton
    - ```JSX
      const PlayPauseButton = () => {...}
      ```
  - Waveform
     - ```JSX
       const Waveform = () => {...}
       ```
#### Parent Wrapper
  - DomAudioPlayer
    - ```JSX
      const DomAudioPlayer = ({ children, src }) => {...}
      ```
#### Export
  ```JS
  DomAudioPlayer.PlayPauseButton = PlayPauseButton
  DomAudioPlayer.SeekPlus10S = SeekPlus10S
  DomAudioPlayer.SeekMinus10S = SeekMinus10S
  DomAudioPlayer.PlaybackSpeed = PlaybackSpeed
  DomAudioPlayer.Volume = Volume
  DomAudioPlayer.Waveform = Waveform
  DomAudioPlayer.CurrentTime = CurrentTime
  DomAudioPlayer.TotalDuration = TotalDuration

  export default DomAudioPlayer
  ```

#### Usage
  ```JSX
  <DomAudioPlayer src={<src>}>
    <DomAudioPlayer.CurrentTime />
    <DomAudioPlayer.TotalDuration />
    <DomAudioPlayer.Waveform />
    <DomAudioPlayer.SeekPlus10S />
    <DomAudioPlayer.PlayPauseButton />
    <DomAudioPlayer.SeekMinus10S />
    <DomAudioPlayer.PlaybackSpeed />
    <DomAudioPlayer.Volume />
  </DomAudioPlayer>
  ```
The advantage of this pattern is, we can compose the player in the UI layout we want, given the `DomAudioPlayer` stays as a parent to the components.

All of the children use Context _(`DomAudioPlayerContext`)_ from the parent _(i.e. `DomAudioPlayer`)_ and we can also avoid prop drilling to individual components and can provide the props directly to the child.

We can create the current `AudioWavePlayer` by some wrapper around the `DomAudioPlayer` and do not worry about the flow and communication b/w components.

```JSX
const DomAudioWavePlayer = ({ src = '' }) => {
  const classes = useDomAudioWavePlayerStyles()
  return (
    <div className={classes.root}>
      <DomAudioPlayer src={src}>
        <div className={classes.audioTimeAndDuration}>
          <Caption bold color="textSecondary">
            <DomAudioPlayer.CurrentTime />
          </Caption>
          <Caption bold color="textSecondary">
            <DomAudioPlayer.TotalDuration />
          </Caption>
        </div>
        <div className={classes.waveform}>
          <DomAudioPlayer.Waveform />
        </div>
        <div className={classes.audioControls}>
          <div className={classes.volume}>
            <DomAudioPlayer.Volume />
          </div>
          <div>
            <DomAudioPlayer.SeekMinus10S />
          </div>
          <div className={classes.playPause}>
            <DomAudioPlayer.PlayPauseButton />
          </div>
          <div>
            <DomAudioPlayer.SeekPlus10S />
          </div>
          <div className={classes.playbackRate}>
            <DomAudioPlayer.PlaybackSpeed />
          </div>
        </div>
      </DomAudioPlayer>
    </div>
  )
}
```
The result for the above would the same as `AudioWavePlayer`
|DomAudioWavePlayer|AudioWavePlayer|
|-|-|
|<img width="1134" alt="Screenshot 2023-02-21 at 17 32 30" src="https://user-images.githubusercontent.com/68113002/220339824-0fe904d0-6b72-42bf-b61d-48c35e40a050.png">|<img width="1136" alt="Screenshot 2023-02-21 at 17 31 59" src="https://user-images.githubusercontent.com/68113002/220339814-91d30015-0543-40d0-a4cb-ecc78d874100.png">|

We would be able to create a new UI with just some line of JSX with no logic and by having styles off-course.

- Code
```JSX
<DomAudioPlayer src={src}>
  <div className={classes.dummy}>
    <div className={classes.playPause}>
      <DomAudioPlayer.PlayPauseButton />
    </div>
    <div className={classes.waveformDummy}>
      <DomAudioPlayer.Waveform />
    </div>
    <Caption bold color="textSecondary" className={classes.audioTimeAndDurationDummy}>
      <DomAudioPlayer.CurrentTime /> /
      <DomAudioPlayer.TotalDuration />
    </Caption>
  </div>
</DomAudioPlayer>
```
- Output
<img width="694" alt="Screenshot 2023-02-21 at 18 03 53" src="https://user-images.githubusercontent.com/68113002/220346691-0c06c160-2983-4815-8bdb-5c24ff575d60.png">


