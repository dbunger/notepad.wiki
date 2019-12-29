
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