# qc-ultra-eq

A web page that sets the bass, mid and treble EQ on Bose QuietComfort Ultra
headphones over Bluetooth, without the Bose app or an account. It also has a
music player, so there is something to listen to while moving the faders.

Open it in Chrome or Edge: https://martyfmelb.github.io/qc-ultra-eq/

## EQ

Pair the headphones with the device first, then press Connect. If that does
not find them, use "Connect over Bluetooth LE". This part needs Chrome or
Edge, and the page has to be loaded over HTTPS.

## Music

The player searches the Internet Archive's
[netlabels collection](https://archive.org/details/netlabels): releases that
netlabels published under Creative Commons licences. Results are releases;
open one to see its tracks, or press Play to queue all of them. The licence
and a link to the release are shown with the track that is playing. The
playlist is kept in the browser between visits. No API key is involved.

## Files

The page is a single file, `index.html`, with no build step.

Unofficial and not affiliated with Bose. The control protocol was documented
by the open-source [bosectl](https://github.com/aaronsb/bosectl) and
[bozo](https://github.com/NerdySouth/bozo) projects.
