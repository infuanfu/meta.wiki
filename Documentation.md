# Space Infrastructure
* 2017-02-25 Shelfing. [Timelapse](http://digital.restriction.management/hdz/infuanfu/DSC_1882.mp4)
* 2017-02-26 Shelfing and workshop wall. [Timelapse #1](http://digital.restriction.management/hdz/infuanfu/DSC_1883.mp4), [Timelapse #2](http://digital.restriction.management/hdz/infuanfu/DSC_1884.mp4)
* 2017-03-04 Air Compressor, Sliding Door Rail & Door 1/2, [Timelapse #1](http://digital.restriction.management/hdz/infuanfu/DSC_1885.mp4), [Timelapse #2](http://digital.restriction.management/hdz/infuanfu/DSC_1886.mp4), [Timelapse #3](http://digital.restriction.management/hdz/infuanfu/DSC_1887.mp4)
* 2017-03-05 Sliding Door 2/2, Shelfing, 3D Printed Door Connectors [Timelapse](http://digital.restriction.management/hdz/infuanfu/DSC_1888.mp4)

# Meta
* [Video editing](Documentation.VideoEditing)
* [Background music for videos](Documentation/FreeMusicForVideos)

# Notes
* Off-camera the timelapse is a .mov container (Nikon D810).
* Mirror-shake is very prominent, so we need to run some stabilization
* <del>Default stabilization metrics help but aren't well-tuned for static shots, needs some work.</del>
* <del>transcode isn't set up to directly output h264 on my machine so I have to go via a huge raw file and use ffmpeg</del>
* There's still light flicker from clouds passing in front of the sun

## Stabilization Workflow (jerky results)
```
transcode -J stabilize -i FOO.MOV
transcode -J transform --mplayer_probe -i FOO.MOV -y raw -o FOO_s.MOV 
ffmpeg -i FOO_s.MOV -vcodec h264 -acodec none -strict -2 FOO.mp4
```

## Stabilization Workflow (good results)
```
#!/bin/bash
transcode -J stabilize=shakiness=1 -i $1
transcode -J transform=smoothing=30 -i $1 -y raw -o s_$1
ffmpeg -i s_$1 -vcodec h264 -acodec none -strict -2 $1.mp4
rm -f s_$1 $i.trf
```