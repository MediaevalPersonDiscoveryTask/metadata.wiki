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

## Face position (`.facetrack`)

```
frame trackID x y w h
```

- `frame`: frame index
- `trackID`: track identifier
- `x`: x position (top left corner)
- `y`: y position (top left corner)
- `w`: width
- `h`: height

## Facial landmarks (`.flandmark`)

```
frameID xmin ymin xmax ymax x0 y0 x1 y1 x2 y2 x3 y3 x4 y4 x5 y5 x6 y6 x7 y7
```

- `frame`: frame index
- `trackID`: track identifier
- `xmin`: x position (top left corner)
- `ymin`: y position (top left corner)
- `xmax`: x position (bottom right corner)
- `ymax`: y position (bottom right corner)
- `x0`: x position of the face center
- `y0`: y position of the face center
- `x1`: x position of the right eye, left corner
- `y1`: y position of the right eye, left corner
- `x2`: x position of the left eye, right corner
- `y2`: y position of the left eye, right corner
- `x3`: x position of the mounth corner left
- `y3`: y position of the mounth corner left
- `x4`: x position of the mounth corner right
- `y4`: y position of the mounth corner right
- `x5`: x position of the right eye, right corner
- `y5`: y position of the right eye, right corner
- `x6`: x position of the left eye, left corner
- `y6`: y position of the left eye, left corner
- `x7`: x position of the nose
- `y7`: y position of the nose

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