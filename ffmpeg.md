
## Set env

```
$env:Path += "C:\Users\gewin\bin\ffmpeg-4.2-win64-static\bin"
```

## Cut by start+end

```
ffmpeg -ss 00:00:00 -i <file> -to 00:11:00 -acodec copy -vcodec copy teil1.ts
ffmpeg -ss 00:00:00 -i <file> -to 00:11:00 -c copy teil1.ts
```

FFmpeg always seeks to the next keyframe. So the actual cutpoint can differ...
Cutting by exact time needs re-encoding what we actually don't want ...

See [docu](https://ffmpeg.org/ffmpeg.html#Options)

## Cut by duration

```
ffmpeg -ss 00:00:00 -i <file> -t <duration> -c copy teil1.ts
```

## Join parts

```
ffmpeg -i 'concat:teil1.ts|teil2.ts' -c copy out.ts
```

## Remove black bars

```
ffmpeg -ss 90 -i .\Asterix_bei_den_Briten.mp4 -vframes 10 -vf cropdetect -f null -

[Parsed_cropdetect_0 @ 000001d36df5ef00] x1:10 x2:712 y1:46 y2:527 w:688 h:480 x:18 y:48 pts:4608 t:0.360000 crop=688:480:18:48

crop=688:480:18:48
```

Check it ...

```
ffplay -vf crop=688:480:18:48 .\Asterix_bei_den_Briten.mp4
```

Do it again ...

```
ffmpeg -i "Asterix in Amerika.ts" -vf crop=688:480:18:48 -acodec copy "Asterix in Amerika.mp4"
```

You must re-encode video. It does not work with just stream copy ... :-(

Thanks to https://superuser.com/questions/810471/remove-mp4-video-top-and-bottom-black-bars-using-ffmpeg ...

## Rotate video

```
ffmpeg -i file.mp4 -vf "transpose=1" out.mp4
```