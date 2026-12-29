# Elifanny

I build with AI and write about it on X: [@Eliffanny](https://x.com/Eliffanny)

I fix bugs in open-source projects. I work with Claude and say so in every pull request. Each fix comes with the steps to reproduce the bug and a note on what was tested and what wasn't.

## Merged in open source

| Project | What was broken | Pull request |
|---|---|---|
| **claude-mem**<br>124k stars | Searching for a whole month or year left out almost everything inside it. | [#8319](https://github.com/thedotmack/claude-mem/pull/8319) |
| **claude-mem**<br>124k stars | File search missed names such as `Résumé.md` or `회의록.md` when the disk stores letters and accents separately, as macOS can. | [#8316](https://github.com/thedotmack/claude-mem/pull/8316) |
| **claude-mem**<br>124k stars | Search in archived conversations found nothing for words in Chinese and Japanese. | [#8310](https://github.com/thedotmack/claude-mem/pull/8310) |
| **CowAgent** (AI assistant)<br>49k stars | Files with accented, Cyrillic or Korean names could not be opened from a reply. | [#4701](https://github.com/zhayujie/CowAgent/pull/4701) |
| **kitty** (terminal)<br>36k stars | Picking a link with the keyboard added a character that follows it, such as `<` or a quote. | [#11257](https://github.com/kovidgoyal/kitty/pull/11257) |
| **OpenMausBot** (AI agent)<br>33k stars | CSV files saved by Excel with semicolons, as in Germany or France, opened as one column or not at all. | [#11003](https://github.com/milind-soni/OpenMausBot/pull/11003) |
| **KOReader** (e-book reader)<br>32k stars | 105 hours of reading time were shown as 15 hours. | [#16651](https://github.com/koreader/koreader/pull/16651) |
| **Readest** (e-book reader)<br>28k stars | Book descriptions lost letters in the list view: "Café" was shown as "Caf". | [#9924](https://github.com/readest/readest/pull/9924) |
| **calibre** (e-book manager)<br>27k stars | Smart quotes turned the wrong way after italic text. | [#3649](https://github.com/kovidgoyal/calibre/pull/3649) |
| **fastfetch**<br>26k stars | The week number changed on the weekday of 1 January instead of on Monday. | [#2921](https://github.com/fastfetch-cli/fastfetch/pull/2921) |
| **Buzz** (offline transcription)<br>24k stars | Subtitles of `wedding_speech.mp4` were saved over the ones of `wedding.mp4`. | [#1786](https://github.com/chidiwilliams/buzz/pull/1786) |
| **pyvideotrans** (video translation)<br>20k stars | Russian, Greek and Polish subtitles were cut in the middle of a word. | [#1669](https://github.com/jianchang512/pyvideotrans/pull/1669) |
| **ImageMagick**<br>18k stars | Arabic and Hebrew captions came out as an empty picture. | [#9309](https://github.com/ImageMagick/ImageMagick/pull/9309) |
| **NiceGUI** (web apps in Python)<br>16k stars | Limits for dragging 3D objects failed as soon as they used `Math.max` or another function. | [#6725](https://github.com/zauberzeug/nicegui/pull/6725) |
| **Dozzle** (Docker logs)<br>15k stars | MySQL 8 startup lines were hidden inside the warning before them. | [#5996](https://github.com/amir20/dozzle/pull/5996) |
| **PPSSPP** (PSP emulator)<br>15k stars | The on-screen keyboard could not write many everyday Korean words. | [#23664](https://github.com/hrydgard/ppsspp/pull/23664) |
| **Luna-Translator**<br>8.7k stars | Downloaded subtitles were cut after "St." and "Dr.", in the middle of a sentence. | [#238](https://github.com/VUILabsAI/Luna-Translator/pull/238) |
| **folium** (maps in Python)<br>7.4k stars | The map with a time slider in the documentation showed January 1970 instead of 2016 to 2019. | [#2537](https://github.com/python-visualization/folium/pull/2537) |
| **docx** (Word files in JavaScript)<br>6k stars | Arabic and Hebrew paragraphs from a web page were indented on the wrong side. | [#4076](https://github.com/dolanmiu/docx/pull/4076) |
| **audio.cpp** (speech and audio AI)<br>5.2k stars | Subtitle times were guessed from the length of the text instead of taken from the speech. | [#1962](https://github.com/0xShug0/audio.cpp/pull/1962) |
| **gptme** (AI agent)<br>4.6k stars | Chats with Russian or Chinese names were all exported as `-.md`. | [#7599](https://github.com/gptme/gptme/pull/7599) |
| **Excel MCP server**<br>4.4k stars | Text formulas cut one character too many after the letter "ß". | [#409](https://github.com/haris-musa/excel-mcp-server/pull/409) |
| **GTSAM** (robot mapping)<br>3.8k stars | Showing a robot's path froze the program with the default settings. | [#3096](https://github.com/borglab/gtsam/pull/3096) |
| **Traccar** (GPS tracking, web app)<br>1.2k stars | Reports could not be saved to Excel when two vehicles had similar long names. | [#2185](https://github.com/traccar/traccar-web/pull/2185) |

More pull requests are in review.
