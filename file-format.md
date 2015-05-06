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
videoID frame trackID personName polygon
```

- `videoID`: video identifier
- `frame`: frame index
- `trackID`: track identifier
- `personName`: person name (according to convention)
- `polygon`: polygon surrounding the face (`x1:y1;x2:y2;...;xn:yn`)

## Unpartitioned Evaluation Map (`.uem`) 

```
videoID NA startTime endTime
```

- `videoID`: video identifier
- `NA`: not applicable
- `startTime`: start time in seconds
- `endTime`: end time in seconds
