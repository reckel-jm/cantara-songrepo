# cantara_songrepo
A Repository with public domain christian songs for Cantara

## About
This repository contains public domain Christian songs which can be importet into Cantara.

## How to use
1. Download Repo (e.g. as Zip or tar.gz) and extract it if necessary
2. Copy the content of the song folder into your local Cantara song directory or set Cantara's song directory to the extracted song folder.
3. The songs should now appear in Cantara

## File formats
- `.song`: lyrics only (classic Cantara format).
- `.song.yml`: lyrics together with the melody and guitar chords. Cantara can show these as sheet music.

### Hymnal numbers
Songs which are part of a German hymnal carry its number as a tag:
- `reference.de-eg`: Evangelisches Gesangbuch (core part, no. 1–535)
- `reference.de-gl`: Glaubenslieder 1

A song with several numbers lists them separated by commas, e.g. `"262, 263"`. The melody and the wording can differ in detail from the printed hymnal.

## Sources of the melodies
The `source` tag of a song names the edition its melody was taken from:
- [Neues Thüringer Choralbuch digital](https://github.com/axelberndt/neues-thueringer-choralbuch-digital) by Axel Berndt and Aida Amiryan-Stein, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [Anhaltisches Choralbuch digital](https://github.com/axelberndt/anhaltisches-choralbuch-digital) by Axel Berndt, Thomas Weber and Aida Amiryan-Stein, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [freehymns](https://github.com/freehymns/hymns), public domain

Changes: only the melody was taken over, the lyrics were laid under it, and the guitar chords were derived from the four-part settings. The melodies themselves are in the public domain. The attribution above has to be kept when these files are passed on.

The lyrics of the English gospel songs and hymns (Fanny Crosby, Charles Wesley, James McGranahan and others) come from freehymns as well, apart from "A Charge to Keep I Have" and "Ye Servants of God"; obvious slips were corrected.

Most melodies and chords of the Christmas songs without a `source` tag are based on the scores of [Musikpiraten/public-domain-season-songs](https://github.com/Musikpiraten/public-domain-season-songs), which are released into the public domain (Unlicense). Some have been transposed or corrected.

Other melodies follow the chorales of J. S. Bach (as noted in the `composer` tag) or, for "Wie soll ich dich empfangen", the [German Wikipedia](https://de.wikipedia.org/wiki/Wie_soll_ich_dich_empfangen).

Where a song is part of the songbook "Macht hoch die Tür – eine Sammlung bekannter Advents- und Weihnachtslieder" (Karlsruhe, November 2023), its key, melody and chords follow that book.
