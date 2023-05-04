## Audio and Image to Video

```shellsession
ffmpeg -loop 1 -i image.jpeg -i audio.m4a -shortest out.mp4
```

## Concat Audio or Video

```shellsession
ffmpeg -f concat -safe 0 -i <(for f in *.m4a; do echo "file '$PWD/$f'"; done) -c copy concat.m4a
```

## Movie to animation GIF

```shellsession
ffmpeg -i input.mov -vf 'fps=15,scale=800:-1' output.gif
```

https://trac.ffmpeg.org/wiki/Seeking

> Input seeking
> The -ss parameter needs to be specified somewhere before -i:

```shellsession
ffmpeg -ss 0 -t 30 -i input.mov -vf 'fps=15,scale=800:-1' output.gif
```

## Extract a specific track

```shellsession
ffmpeg -i input.mkv -map 0:v:0 -map 0:a:0 -codec copy output.mp4
```

```shellsession
ffmpeg -i input.mkv -map 1:a -c copy track1.aac
```

```shellsession
ffmpeg -i input.mkv -map 0:2 -c copy track2.aac
```

```shellsession
ffmpeg -i input.mkv -map 0:s:0 -c:s copy sub1.sup
```

## Convert image files

```shellsession
magick mogrify -format jpeg *.HEIC
```

```shellsession
magick mogrify -resize 2560x *.png
```

## Convert PDF to image

```shellsession
convert -density 300 in.pdf out-%d.png
```
