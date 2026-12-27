<!-- markdownlint-disable MD007 -->

# Индексация

## Структура индексного файла

Индексный файл (`index.txt`) находится рядом с аудиофайлами и имеет атрибут скрытого файла.  
Используется кодировка `UTF-8`.  
В примерах используются маркеры форматирования для ручной отправки через Telegram.

В следующих разделах описано, какая информация содержится в файле.

### Название и тип релиза

Название извлекается из тега `Album`.  
Отображаемое название релиза зависит от его типа: `Album`, `Compilation`, `Album + Soundtrack`, `Single` и так далее.

Например:

- `💿 **Album + Soundtrack:** Persona 3 Reload: Original Soundtrack`
- `💿 **Album:** Stories That Last Through the Sleepless Nights`

### Алиасы (псевдонимы, транслитерации, переводы)

Добавляются при необходимости.

Например:

- `🔗 **Artist aliases:** Nanahoshi Orchestra, Nanahoshi Kangengakudan, FujuniseikouyuuP, HujuniseikouyuuP, 不純異性交遊P, Iwami Takashi`
- `🔗 **Artist aliases:** Yousei Teikoku, Das Feenreich`
- `🔗 **Release aliases:** Makeinu ni Ankouru wa Iranai, A Loser Doesn't Need an Encore`

### Исполнитель релиза

Извлекается из тега `Album Artist`.

Например:

- `👤 **Artist:** ヨルシカ`
- `👤 **Artist:** Bring Me the Horizon`

### Год выхода релиза

Извлекается из тега `Date`.

Например:

- `📅 **Release year:** 2025`
- `📅 **Release year:** 2004`

### Жанры

Извлекаются из тега `Genre`.

Например:

- `🎺 **Genre:** Pop, Rock`
- `🎺 **Genre:** Pop, Jazz, Electronic`

### Поджанры

Извлекаются из тега `Style`.  
  
Например:

- `🎺 **Style:** Jazz Pop, Breakcore, Experimental`
- `🎺 **Style:** Metalcore, Post-Hardcore, Alternative Metal`  

Примечание: Содержимое тегов жанра и поджанра может дублироваться, например, `Drumstep`.

### Продолжительность

Например:

- `🕰 **Total duration:** 53:42`
- `🕰 **Total duration:** 1:21:45`
- `🕰 **Duration:** 3:02` (слово Total опускается в случае синглов)

### Качество

Формат качества для релизов в формате без потерь:

```text
<Источник> [<Кодек>/<Битовая глубина>/<Частота дискретизации>]: <Номера песен - при необходимости>
```

Например:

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

Формат качества для релизов в формате с потерями:

```text
`<Источник> [<Кодек>/<Битрейт и тип битрейта>/<Частота дискретизации>]: <Номера песен - при необходимости>`
```

Например:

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

### Информация о компакт-диске

Добавляется в файл только в том случае, если релиз выпускается на CD.  
  
Указываются:
  
- Каталожный номер (тег `Catalog Number`).
- Отметки о наличии .cue и .log файлов: `[CUE+LOG]`, `[NO CUE]`, `[NO LOG]`.
- Оценка лога (log score), полученная в [cambia](https://logs.musichoarders.xyz/), в формате `[XX%LOG]`: `[100%LOG]`.
- Отметка о собственном рипе: `[SELF-RIP]`.

Например:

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

### Треклист

Треклист не добавляется, если релиз содержит один трек.

Если релиз содержит один диск, то номера треков пишутся без номера диска, но сохраняется ведущий ноль, например:

```text
📝 **Tracklist:**
01. Can You Feel My Heart
02. The House of Wolves
03. Empire (Let Them Sing)
...
```

---

Если в релизе несколько дисков, то номер диска включается, например:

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

Если исполнитель трека отличается от исполнителя альбома (например, в сборниках) или является приглашенным артистом, то это указывается в треклисте.

Например:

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

### Заметки

Добавляются при необходимости.

Например:

- `🏷 Notes: lyrics for track 15 will not be provided as it is a mix`

### Хештеги

Необходимы для поиска релиза в архиве.

Добавляются следующие хештеги:

- Источник (тег `Media`).
- Отметка о собственном рипе (`#selfrip`).
- Год выхода релиза (тег `Date`).  
  Сначала пишется год, а потом буква `y`, потому что хештеги, содержащие только числа, не воспринимаются Telegram и не становятся кликабельными.   Например: `#2012y`.
- Десятилетие выхода релиза.  
  Сначала пишется десятилетие, а потом буква `s`.  
  Например: `#1980s`.
- Жанры (тег `Genre`) и поджанры (тег `Style`) (нормализуются в хештеги: используется нижний регистр, пробелы, дефисы и прочая пунктуация удаляются).  
- Классификация вокала.  
  Например: `#instrumental`, `#femalevocalist`, `#malevocalist`, `#choir`.
- Инди-хештег (`#indie`).
- Язык вокала или исполнения.  
  Например: `#english`, `#russian`, `#german`, `#japanese`.
- Другие хештеги.

Например:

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

## Примеры

### Альбом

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

### Альбом + Сборник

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

### Сингл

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
