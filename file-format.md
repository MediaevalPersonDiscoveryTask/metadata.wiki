## Temporal segmentation (`.MESeg`)

```
videoID startTime endTime startFrame endFrame trackID personName confidence
```

- `videoID`: video identifier
- `startTime`: start time in seconds
- `endTime`: end time in seconds
- `startFrame`: start frame index
- `endFrame`: end frame index
- `trackID`: track (or speech turn) identifier
- `personName`: person name
- `confidence`: confidence

## Face position (`.position`)

```
frame trackID x y w h
```

- `frame`: frame index
- `trackID`: track identifier
- `x`: x position (top left corner)
- `y`: y position (top left corner)
- `w`: width
- `h`: height

## Unpartitioned Evaluation Map (`.uem`) 

```
videoID NA startTime endTime
```

- `videoID`: video identifier
- `NA`: not applicable
- `startTime`: start time in seconds
- `endTime`: end time in seconds

## Transcriber (`.trs`)

See http://trans.sourceforge.net/  
`.trs` files provide speech transcription and speaker annotation (who speaks what and when).

## Viper (`.xgtf`)

See http://viper-toolkit.sourceforge.net/  
`.xgtf` files provide overlaid text transcription and faces annotation.

## Video index (`.idx`)

Video index files are useful to convert `.avi` frame number as read by OpenCV to actual timestamps.

```
frame type offset timestamp
```

- `frame`: frame index (as read with OpenCV)
- `type`: frame type (`I` or `B` or `P`) 
- `offset`: file offset (in bytes)
- `timestamp`: corresponding timestamp