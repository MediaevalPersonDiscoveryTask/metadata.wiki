## trs (video.trs)

Audio manual annotation (speaker identity and speech transcription) in the Transcriber format


# file format

## xgtf (video.xgtf)

Video annotation (face position, overlaid text transcription) in XGTF format (Viper)


## idx (video.MPG.idx)

Indexes of the video files, to convert frame number of the video.avi read with opencv to timestamp

```
frameID typeFrame positionInTheVideo timestamp
```

- `frameID`: frame number of the video.avi read with opencv
- `typeFrame`: `I` or `B` or `P` 
- `positionInTheVideo`: position in octet in the video file
- `timestamp`: corresponding timestamp