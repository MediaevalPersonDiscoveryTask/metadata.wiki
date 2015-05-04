# Metadata

All meta data associated to the REPERE corpus

## Automatic

## Manual

Contains manual annotations

### facePosition

Position of the faces in the annotated frames

### faceSegmentation

Temporal segmentation of the faces appearing in the annotated frames

### OCRSegmentation

Temporal segmentation of the overlaid names appearing in the annotated frames

### speakerSegmentation

Temporal speakers segmentation in the uem parts

### SpokenSegmentation

Temporal segmentation of the pronounced names in the uem parts


## Reference (.ref)

```
videoID shotNumber personName
```

- `videoID`: unique video identifier
- `shotNumber`: shot number
- `personName`: person name (according to convention)

## Evidence reference (.eviref)

```
videoID shotNumber personName evidenceSource
```

- `videoID`: unique video identifier
- `shotNumber`: shot number
- `personName`: person name (according to convention)
- `evidenceSource`: `audio` or `image` or `both` 


## Shot List (shotSegmentation/video.shot)

```
videoID shotNumber startTime endTime startFrame endFrame
```

- `videoID`: unique video identifier
- `shotNumber`: shot number
- `startTime`: start time in seconds
- `endTime`: end time in seconds
- `startFrame`: start frame index
- `endFrame`: end frame index



## uri list (uri_lst/uri.set.lst)

```
videoID
```

- `videoID`: unique video identifier



## data path (dataPath.lst)

Path to the different ressources for an videoID (in the folder `REPERE/DATA/SOURCE DATA/` for the REPERE corpus)

```
videoID waveFile videoAVIFile videoMPEGFile trsFile xgtfFile idxFile
```

- `videoID`: unique video identifier
- `waveFile`: path to the videoID.wav file
- `videoAVIFile`: path to the videoID.avi file
- `videoMPEGFile`: path to the videoID.MPG file
- `trsFile`: path to the videoID.trs file
- `xgtfFile`: path to the videoID.xgtf file
- `idxFile`: path to the videoID.MPEG.idx


## segment.uem

Annotated part 

```
videoID layer startTime endTime
```

- `videoID`: unique video identifier
- `layer`: layer id
- `startTime`: start time in seconds
- `endTime`: end time in seconds
