# The Síncopas Homepage

This is The Síncopas homepage source code. It is deployed to https://thesincopas.com

## Developing

The site is plain HTML and CSS with no build step. Open `index.html` in a browser to preview it.

GitHub Pages publishes the `main` branch as-is.

`favicon.svg` is the source for `favicon.png`. After editing it, run `sips -s format png -z 128 128 favicon.svg --out favicon.png`.

The tracks in `audio/` come from the band's YouTube videos:

1. Extract the audio: `yt-dlp -f "ba[ext=m4a]" -x --audio-format m4a <video URL>`
2. Cut false starts (Romance de Barrio at 7.7 s, Mil Pasos at 37.15 s): `ffmpeg -ss <seconds> -i in.m4a -c copy out.m4a`
3. Measure loudness with `ffmpeg -i in.m4a -af ebur128 -f null -`, then bring it to -18 LUFS: `ffmpeg -i in.m4a -af "volume=<-18 minus measured>dB,aresample=176400,alimiter=limit=-1.5dB:level=0:attack=1:release=60,aresample=44100" -c:a aac_at -b:a 160k -movflags +faststart out.m4a`
