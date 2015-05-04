
## Mediaeval segmentation (.MESeg)

```
videoID startTime endTime startFrame endFrame trackID personName confidence
```

- `videoID`: unique video identifier
- `startTime`: start time in seconds
- `endTime`: end time in seconds
- `startFrame`: start frame index
- `endFrame`: end frame index
- `trackID`: unique identifier of the track
- `personName`: person name (according to convention)
- `confidence`: confidence

## face position (*position)

```
annotatedFrame trackID personName pointsPosition
```

- `annotatedFrame`: frame manually annotated
- `trackID`: unique identifier of the track
- `personName`: person name (according to convention)
- `pointsPosition`: position of some points around the face x1:y1;x2:y2;...xn:yn
