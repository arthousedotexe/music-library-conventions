<!-- markdownlint-disable MD007 -->

# Indexing

## Index file structure

The index file (`index.txt`) is located in the same folder as the audio files and is set as hidden.  
The encoding used is `UTF-8`.  
The examples use formatting markers for manual posting via Telegram.

The following sections describe information included in this file.

### Release title and type

Title is extracted from `Album` tag.  
Displayed release title depends on its type: `Album`, `Compilation`, `Album + Soundtrack`, `Single`, and so on.

For example:

- `💿 **Album + Soundtrack:** Persona 3 Reload: Original Soundtrack`
- `💿 **Album:** Stories That Last Through the Sleepless Nights`

### Aliases (pseudonyms, transliterations, translations)

Added when applicable.

For example:

- `🔗 **Artist aliases:** Nanahoshi Orchestra, Nanahoshi Kangengakudan, FujuniseikouyuuP, HujuniseikouyuuP, 不純異性交遊P, Iwami Takashi`
- `🔗 **Artist aliases:** Yousei Teikoku, Das Feenreich`
- `🔗 **Release aliases:** Makeinu ni Ankouru wa Iranai, A Loser Doesn't Need an Encore`

### Album artist

Extracted from `Album Artist` tag.  

For example:

- `👤 **Artist:** ヨルシカ`
- `👤 **Artist:** Bring Me the Horizon`

### Release year

Extracted from `Date` tag.

For example:

- `📅 **Release year:** 2025`
- `📅 **Release year:** 2004`

### Genres

Extracted from `Genre` tag.

For example:

- `🎺 **Genre:** Pop, Rock`
- `🎺 **Genre:** Pop, Jazz, Electronic`

### Styles

Extracted from `Style` tag.

- `🎺 **Style:** Jazz Pop, Breakcore, Experimental`
- `🎺 **Style:** Metalcore, Post-Hardcore, Alternative Metal`  

Note: `Genre` and `Style` tags may overlap, for example `Drumstep`.

### Duration

For example:

- `🕰 **Total duration:** 53:42`
- `🕰 **Total duration:** 1:21:45`
- `🕰 **Duration:** 3:02` (word "Total" is omitted for singles)

### Quality

Lossless release quality format:

```text
`<Source> [<Codec>/<Bit depth>/<Sample rate>]: <Track numbers when applicable>`
```

For example:

```text
🎧 **Quality:**
WEB [FLAC/24-bit/96 kHz]
```

```text
🎧 **Quality:**
WEB [FLAC/16-bit/44.1 kHz]: tracks 01-11
WEB [FLAC/24-bit/44.1 kHz]: tracks 12-13
```

---

Lossy release quality format:

```text
`<Source> [<Codec>/<Bitrate and bitrate type>/<Sample rate>]: <Track numbers when applicable>`
```

For example:

```text
🎧 **Quality:**
WEB [AAC/256 kbps VBR/48 kHz]
```

```text
🎧 **Quality:**
WEB [FLAC/16-bit/44.1 kHz]: tracks 1.01-1.07, 1.10, 2.01-2.08
WEB [MP3/320 kbps CBR/44.1 kHz]: track 1.08
WEB [AAC/192 kbps VBR/48 kHz]: track 1.09
```

### CD Information

Added to the file only if release is issued on CD.

The following details are included:

- Catalog number (`Catalog Number` tag).
- Indicators for the presence of .cue and .log files: `[CUE+LOG]`, `[NO CUE]`, `[NO LOG]`.
- Log score obtained via [cambia](https://logs.musichoarders.xyz/) in the `[XX%LOG]` format: `[100%LOG]`.
- Self-rip tag: `[SELF-RIP]`.

For example:

```text
ℹ️ **CD Info:**
[ARCH-0001] [CUE+LOG] [100%LOG]
```

```text
ℹ️ **CD Info:**
[UPCH-2209] [CUE+LOG] [100%LOG] [SELF-RIP]
```

```text
ℹ️ **CD Info:**
[ARS-023] [NO CUE] [60%LOG]
```

### Tracklist

Tracklist is not added if release contains only one track.

If release has one disc, track numbers omit the disc number while keeping leading zero, for example:

```text
📝 **Tracklist:**
01. Can You Feel My Heart
02. The House of Wolves
03. Empire (Let Them Sing)
...
```

---

If release has multiple discs, the disc number is included, for example:

```text
📝 **Tracklist:**
Disc 1:
1.01. 夏の肖像
1.02. 都落ち
1.03. ブレーメン
...

Disc 2:
2.01. 第一夜
2.02. 第二夜
2.03. 第三夜
...
```

If track artist differs from album artist (for example, in compilations) or is a guest artist, this is indicated in tracklist.

For example:

```text
📝 **Tracklist:**
01. Shihori - Blue Sky Magic
02. T.Stebbins - CHINA GAL
03. lily-an - Break the Chain
04. YUMIKO - Like a Shooting Star
05. (V)・∀・(V) - Endless, Sleepless Night
...
```

```text
📝 **Tracklist:**
...
09. Breaking Up Slowly
10. Dance Till We Die
11. For Free (feat. Zella Day, Weyes Blood)
```

```text
📝 **Tracklist:**
01. canyoufeelmy<3.tmpx (remix by Casiio & No Spirit)
02. (U)topia.drm (remix by lophiile)
03. in_the_dark.ech (remix by Kanisan)
04. followU.bnd (remix by Dimension 32)
```

### Notes

Added when applicable.

For example:

- `🏷 Notes: lyrics for track 15 will not be provided as it is a mix`

### Hashtags

Needed to search for a release in the archive.

The following hashtags are added:

- Source (`Media` tag).
- Self-rip hashtag (`#selfrip`).
- Release year (`Date` tag).  
  Year comes first, followed by the letter `y`, because hashtags containing only numbers are not recognized by Telegram and do not become clickable.  
  For example: `#2012y`.
- Release decade.  
  Decade comes first, followed by the letter `s`.  
  For example: `#2010s`, `#1980s`.
- Genres (`Genre` tag) and styles (`Style` tag) (normalized into hashtags: converted to lowercase, spaces, hyphens and other punctuation are removed).  
- Vocal classification.  
  For example: `#instrumental`, `#femalevocalist`, `#malevocalist`, `#choir`.
- Indie hashtag (`#indie`).
- Vocal or performance language.  
  For example: `#english`, `#russian`, `#german`, `#japanese`.
- Other hashtags.

For example:

```text
📌 **Tags:**
#web, #2025y, #2020s, #lofi, #instrumental
```

```text
📌 **Tags:**
#cd, #selfrip, #2020y, #2020s, #pop, #rock, #jpop, #poprock, #indierock, #indiepop, #femalevocalist, #indie, #japanese
```

```text
📌 **Tags:**
#web, #2013y, #2010s, #rock, #metalcore, #posthardcore, #alternativemetal, #malevocalist, #english
```

## Examples

### Album

```text
💿 **Album:** 二人称
🔗 **Release aliases:** Nininshou, Second Person
👤 **Artist:** ヨルシカ
🔗 **Artist aliases:** Yorushika
📅 **Release year:** 2026
🎺 **Genre:** Pop, Jazz
🎺 **Style:** Jazz Pop, Indie Pop, J-Pop
🕰 **Total duration:** 1:21:18

🎧 **Quality:**
WEB [FLAC/24-bit/96 kHz]

📝 **Tracklist:**
01. 早朝、郵便受け
02. 雲になる
03. 花も騒めく
04. 魔性
05. プレイシック
06. ポスト春
07. 太陽
08. 晴る
09. 忘れてください
10. 修羅
11. 火星人
12. ルバート
13. 火葬
14. アポリア
15. へび
16. うめき
17. 啄木鳥
18. ヒッチコック (Re-Recording)
19. 月光浴
20. 千鳥
21. 櫂
22. 海へ

📌 **Tags:**
#web, #2026y, #2020s, #pop, #jazz, #jazzpop, #indiepop, #jpop, #femalevocalist, #indie, #japanese
```

### Album + Compilation

```text
💿 **Album + Compilation:** TOHO EUROBEAT VOL.4 PERFECT CHERRY BLOSSOM
👤 **Artist:** A-One
📅 **Release year:** 2011
🎺 **Genre:** Electronic, Doujin
🎺 **Style:** Eurobeat, Touhou
🕰 **Total duration:** 44:34

🎧 **Quality:**
CD [FLAC/16-bit/44.1 kHz]

ℹ️ **CD Info:**
[AONE-0011] [CUE+LOG] [100%LOG]

📝 **Tracklist:**
01. はにーぽけっと - ゼンマイ恋時計 (T.E.B Summer Mix)
02. ランコ - Dreamin' Girl
03. あにろく!, 魔王デビル - Break into the Dark
04. Odyssey - Adequate
05. Shihori - Bloody Night
06. (V)・∀・(V) - Anything for You
07. Odyssey, The DNA Team - FINAL BREATH
08. Nagisa, Tetsuco - Wish Upon the Sky
09. 3L - Leave My Key
10. AXEL.K - Get it Done

📌 **Tags:**
#cd, #2011y, #2010s, #electronic, #doujin, #eurobeat, #touhou, #femalevocalist, #malevocalist, #english, #japanese
```

### Single

```text
💿 **Single:** ''''''
👤 **Artist:** x0o0x_
📅 **Release year:** 2021
🎺 **Genre:** Pop
🎺 **Style:** J-Pop
🕰 **Duration:** 2:32

🎧 **Quality:**
WEB [FLAC/24-bit/44.1 kHz]

📌 **Tags:**
#web, #2021y, #2020s, #pop, #jpop, #femalevocalist, #indie, #japanese
```
