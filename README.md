# Hearframe score catalogue

This repository holds only releases: the score catalogue that the Hearframe app (formerly music-viz) reads to suggest a score for the recording you are playing. It has no code. The app and the tools that build a release live in a separate repository.

## What a release holds

Each release has these files, with no folders:

- `release.json`: the release version, the build date, the pinned version of every source, and the size and SHA-256 hash of every other file.
- `index.sqlite`: the works, editions, aliases and catalogue numbers that the app searches.
- `shards.json`: which shard holds each score.
- `scores-01.zip`, `scores-02.zip` and so on: the scores, about 10 MB per shard, grouped by composer. A shard is an uncompressed zip of score packages, one per edition.

The app downloads `release.json` once a day. When the version changes, it downloads the index and `shards.json`. It downloads a shard the first time you pick a score from it and checks the hash of the shard and then of the score.

## Where the scores come from

Every score keeps its source and licence, and the app shows both wherever it offers the score.

| Source | By | Licence |
|---|---|---|
| [DCML corpora](https://github.com/DCMLab) | Digital and Cognitive Musicology Lab (DCML), École Polytechnique Fédérale de Lausanne | CC BY-NC-SA 4.0 |
| [ASAP](https://github.com/fosfrancesco/asap-dataset) | Francesco Foscarin, Andrew McLeod, Philippe Rigaux, Florent Jacquemard and Masahiko Sakai | CC BY-NC-SA 4.0 |
| [OpenScore](https://github.com/OpenScore) (Lieder and String Quartets) | OpenScore and the MuseScore volunteers who transcribed the scores | CC0 1.0 |
| [KernScores](https://github.com/craigsapp) | Craig Stuart Sapp, CCARH, Stanford University | CC BY-NC-SA 4.0 |
| [The Mutopia Project](https://www.mutopiaproject.org) | Mutopia's volunteer typesetters; each piece names its own | Public Domain, CC BY-SA 2.5 to 4.0, CC BY 3.0 |
| [PDMX](https://zenodo.org/records/15571083) | Phillip Long, Zachary Novack, Taylor Berg-Kirkpatrick and Julian McAuley, from scores shared on MuseScore | CC0 1.0, Public Domain |
| [IMSLP](https://imslp.org) scans read by optical music recognition (since release 2026.12.17-omr) | The editions on IMSLP, read by the Legato 2 model and checked against a recording by the Hearframe author; each score names its IMSLP file and, where the licence asks, the editor or typesetter | Public Domain, or the Creative Commons licence IMSLP gives the file (CC BY 3.0 for the K. 466 transcription by Gory) |

The app's About page shows how many editions each source gives in the installed release.

## Licences

Each score keeps its own licence when it goes into a release.

- CC0 and Public Domain scores may be used for anything.
- CC BY and CC BY-SA scores may be used with credit; changed versions of CC BY-SA scores keep that licence.
- CC BY-NC-SA scores may be shared and changed with credit, under the same licence, and not for commercial use. Hearframe is free, and neither the app nor these releases are sold.

If you made one of these scores and want its credit changed or the score removed, open an issue.
