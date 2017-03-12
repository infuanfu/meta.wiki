# Video Editing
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

## Proper Eidting
Use KDEnlive, it does everything we need and also comes with stabilizer support (not yet tested)