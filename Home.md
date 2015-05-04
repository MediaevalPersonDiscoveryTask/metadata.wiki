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

.ref files provide manual annotation of the list of shots. The file format is described at https://github.com/MediaevalPersonDiscoveryTask/evaluation/wiki/File-format

## Evidence reference (.eviref)

The .eviref files provides the list of shots that can serve as evidence. The file format is described at 
https://github.com/MediaevalPersonDiscoveryTask/evaluation/wiki/File-format

## Shot List (shotSegmentation/video.shot)

Automatic segmentation of videos into shots is provided by the task organizers. Participants should rely on this list of shots to return their submissions. The file format is described at https://github.com/MediaevalPersonDiscoveryTask/evaluation/wiki/File-format

## uri list (uri_lst/uri.set.lst)

Video list of the different dataset used during the REPERE evaluation campaign 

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

Details on the file format provides in the ELDA package is done at https://github.com/MediaevalPersonDiscoveryTask/metadata/wiki/ELDA-package-information


## segment.uem

Annotated part 

```
videoID layer startTime endTime
```

- `videoID`: unique video identifier
- `layer`: layer id
- `startTime`: start time in seconds
- `endTime`: end time in seconds
