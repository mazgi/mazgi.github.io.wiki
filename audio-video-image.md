## Audio and Image to Video

```shellsession
ffmpeg -loop 1 -i image.jpeg -i audio.m4a -shortest out.mp4
```

## Concat Audio or Video

```shellsession
ffmpeg -f concat -safe 0 -i <(for f in *.m4a; do echo "file '$PWD/$f'"; done) -c copy concat.m4a
```

See also https://trac.ffmpeg.org/wiki/Concatenate#Automaticallygeneratingtheinputfile

> If your shell supports process substitution (like Bash and Zsh), you can avoid explicitly creating a list file and do the whole thing in a single line. This would be impossible with the concat protocol (see below). Make sure to generate absolute paths here, since ffmpeg will resolve paths relative to the list file your shell may create in a directory such as "/proc/self/fd/".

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

## Extract images from a video

```shellsession
ffmpeg -i input.mp4 -ss 00:01 -t 1 -vf "fps=1,scale=800:-1" "output-%02d.png"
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
