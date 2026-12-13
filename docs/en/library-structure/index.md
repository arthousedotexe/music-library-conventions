# Library Structure

## Directory Structure

Audio files are stored in two directories:

- `music library` is the main library directory and is used for sharing.
- `music sharing` is dedicated for sharing releases excluded from the main library (for example, physical releases when a higher-quality digital version exists in `music library`).

Both directories have the same structure, so everything described below applies to each of them.

---

The path to a digital release follows this structure:

```text
<Library directory>/WEB/<Album Artist>/<Release Year> - <Album Title>
```

For example:

- `music library/WEB/Ice Cube/1992 - The Predator`
- `music library/WEB/Lana Del Rey/2012 - Born to Die - The Paradise Edition (Special Version)`

---

The path to a physical release follows this structure:

```text
<Library directory>/CD/<Album Artist>/[<Catalog Number>] [Log score] [Self-rip tag] <Release Year> - <Album Title>
```

For example:

- `music library/CD/妖精帝國/[ARCH-0001] [100%LOG] 2005 - stigma`
- `music sharing/CD/Demetori/[DECD-0006] [100%LOG] [SELF-RIP] 2009 - 曼衍珠汝華 ~ Nada Upasana Pundarika`

## Directory Naming

Forbidden characters in directory names (replaced with underscore character `_`):

- Characters that are invalid in Windows: `\/:*?"<>|`.
- ASCII control characters.
- Non-breaking and zero-width spaces.
- The dot character `.`, because directory names cannot end with it on Windows.

!!! warning
    Fancy Unicode characters that resemble ASCII letters, numbers, or punctuation marks are replaced with their ASCII equivalents, or with underscore if no equivalent exists. For more details, see [guide by a MusicHoarders member](https://musichoarders.xyz/reference/bibles/the-salty-bible/#35-do-not-use-fancy-unicode-symbols-for-common-punctuation-marks).  
    This applies only when such Unicode characters carry no semantic weight.  
    This does not apply when Unicode characters are used intentionally (as in this [Bandcamp release](https://00000ooooo.bandcamp.com/album/--5)) or are [part of a writing system](https://en.wikipedia.org/wiki/Japanese_punctuation).

Examples:

- `TOHO EUROBEAT VOL.1` is replaced by `TOHO EUROBEAT VOL_1`.
- `POST HUMAN: SURVIVAL HORROR` is replaced by `POST HUMAN_ SURVIVAL HORROR`.
- Unicode characters in `妖精帝國` are not replaced with underscores, as they are part of a writing system.
- Unicode characters in `(V)・∀・(V)` are not replaced with underscores, because they are used intentionally by artist.

## File Naming

Each track within a release directory follows this naming convention:

```text
<Disc Number>.<Track Number with leading zero>. <Track Title>.<Extension>
```

For example:

- `1.07. It Was a Good Day.flac`
- `2.01. Ride.flac`

---

The corresponding lyrics files use the same base filename with the `.lrc` extension:

- `1.07. It Was a Good Day.lrc`
- `2.01. Ride.lrc`

---

Forbidden characters in file names (replaced with underscore character `_`):

- Characters that are invalid in Windows: `\/:*?"<>|`.
- ASCII control characters.
- Non-breaking and zero-width spaces.

!!! warning
    Fancy Unicode characters that resemble ASCII letters, numbers, or punctuation marks are replaced with their ASCII equivalents, or with underscore if no equivalent exists. For more details, see [guide by a MusicHoarders member](https://musichoarders.xyz/reference/bibles/the-salty-bible/#35-do-not-use-fancy-unicode-symbols-for-common-punctuation-marks).  
    This applies only when such Unicode characters carry no semantic weight.  
    This does not apply when Unicode characters are used intentionally (as in this [Bandcamp release](https://00000ooooo.bandcamp.com/album/--5)) or are [part of a writing system](https://en.wikipedia.org/wiki/Japanese_punctuation).

Examples:

- `why you gotta kick me when i'm down?` is replaced by `why you gotta kick me when i'm down_`.
- `Light travel distance / RAYTO MIX` is replaced by `Light travel distance _ RAYTO MIX`.
- `感情の魔天楼 ～ World's End` (tilde Unicode) is replaced by `感情の魔天楼 ~ World's End` (tilde ASCII).
- Unicode characters in the `ハートに火をつけて` are not replaced with underscores, as they are part of a writing system.
- Unicode infinity symbol in `Miracle∞Hinacle` is not replaced with underscore, because it is used intentionally in title.

!!! info
    I use the original names of artists, releases and tracks and do not translate or transliterate them, as this may lead to a loss of nuances and errors.

## Release Structure

Each release directory follows this structure:

- Audio files (`.flac`, `.m4a`, `.mp3` and so on), see [Audio Formats](../audio-formats/index.md) section.
- Lyrics files (`.lrc`), see [Lyrics](../lyrics/index.md) section.
- External release cover (`cover`), see [Covers, Scans, Booklets](../covers-and-booklets/index.md/#cover-types-and-formats) section.
- Index file (`index.txt`), see [Indexing](../indexing/index.md) section.
- Directory with physical release scans (`scans`), when applicable, see [Covers, Scans, Booklets](../covers-and-booklets/index.md/#scanning) section.
- Directory with other materials (`other materials`), when applicable, see [Covers, Scans, Booklets](../covers-and-booklets/index.md/#additional-covers) section.
- `.cue`, `.log` and `.accurip` files, when applicable, see [Ripping](../ripping/index.md) section.

For example:

![Example](../../images/library-example.png)
