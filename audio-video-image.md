## Movie to animation GIF

```shellsession
ffmpeg -i input.mov -vf 'fps=15,scale=800:-1' output.gif
```

## Convert image files

```shellsession
mogrify -format jpeg *.HEIC
```
