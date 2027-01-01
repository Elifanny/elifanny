# Elifanny

I build with AI and write about it on X: [@Eliffanny](https://x.com/Eliffanny)

I fix bugs in open-source projects. I work with Claude and say so in every pull request. Each fix comes with the steps to reproduce the bug and a note on what was tested and what wasn't.

## Merged in open source

| Project | What was broken | Pull request |
|---|---|---|
| **Oh My Zsh** (terminal setup)<br>192k stars | On a Mac, 2 hours 5 minutes of battery were shown as `2:5` instead of `2:05`. | [#14412](https://github.com/ohmyzsh/ohmyzsh/pull/14412) |
| **Graphify** (code maps for AI agents)<br>167k stars | Classes with Russian, Chinese or Greek names lost their links or were linked to the wrong class. | [#6372](https://github.com/Graphify-Labs/graphify/pull/6372), shipped in [0.9.139](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.139) |
| **claude-mem**<br>124k stars | Searching for a whole month or year left out almost everything inside it. | [#8319](https://github.com/thedotmack/claude-mem/pull/8319) |
| **claude-mem**<br>124k stars | File search missed names such as `Résumé.md` or `회의록.md` when the disk stores letters and accents separately, as macOS can. | [#8316](https://github.com/thedotmack/claude-mem/pull/8316) |
| **claude-mem**<br>124k stars | Search in archived conversations found nothing for words in Chinese and Japanese. | [#8310](https://github.com/thedotmack/claude-mem/pull/8310) |
| **OpenMAIC** (AI classroom)<br>50k stars | Dates on charts imported from PowerPoint were shown as numbers such as 46023. | [#2930](https://github.com/THU-MAIC/OpenMAIC/pull/2930) |
| **CowAgent** (AI assistant)<br>49k stars | Files with accented, Cyrillic or Korean names could not be opened from a reply. | [#4701](https://github.com/zhayujie/CowAgent/pull/4701) |
| **CowAgent** (AI assistant)<br>49k stars | Searching for `отчёт` did not find the file `Отчёт за декабрь.md`. | [#4768](https://github.com/zhayujie/CowAgent/pull/4768) |
| **Trilium** (notes)<br>39k stars | Scripts did not start when the notes inside them had Russian or Chinese titles. | [#13398](https://github.com/TriliumNext/Trilium/pull/13398) |
| **kitty** (terminal)<br>36k stars | Picking a link with the keyboard added a character that follows it, such as `<` or a quote. | [#11257](https://github.com/kovidgoyal/kitty/pull/11257) |
| **OpenMausBot** (AI agent)<br>33k stars | CSV files saved by Excel with semicolons, as in Germany or France, opened as one column or not at all. | [#11003](https://github.com/milind-soni/OpenMausBot/pull/11003) |
| **KOReader** (e-book reader)<br>32k stars | 105 hours of reading time were shown as 15 hours. | [#16651](https://github.com/koreader/koreader/pull/16651) |
| **Actual Budget** (personal finance)<br>31k stars | Russian and Central European bank statements were imported with unreadable payee names. | [#10202](https://github.com/actualbudget/actual/pull/10202) |
| **Text-to-CAD** (3D models with AI)<br>30k stars | Search could not find models saved on a Mac with й, ä or Korean letters in the name. | [#1143](https://github.com/earthtojake/text-to-cad/pull/1143) |
| **Readest** (e-book reader)<br>28k stars | Book descriptions lost letters in the list view: "Café" was shown as "Caf". | [#9924](https://github.com/readest/readest/pull/9924) |
| **calibre** (e-book manager)<br>27k stars | Smart quotes turned the wrong way after italic text. | [#3649](https://github.com/kovidgoyal/calibre/pull/3649) |
| **fastfetch**<br>26k stars | The week number changed on the weekday of 1 January instead of on Monday. | [#2921](https://github.com/fastfetch-cli/fastfetch/pull/2921) |
| **AutoClip** (AI video clipping)<br>26k stars | The "peak creative hour" was counted in UTC instead of the viewer's time zone. | [#1474](https://github.com/zhouxiaoka/autoclip/pull/1474) |
| **Buzz** (offline transcription)<br>24k stars | Subtitles of `wedding_speech.mp4` were saved over the ones of `wedding.mp4`. | [#1786](https://github.com/chidiwilliams/buzz/pull/1786) |
| **Buzz** (offline transcription)<br>24k stars | "Extract speech" on `wedding.mp4` overwrote and deleted the user's own `wedding_speech.mp3`. | [#1789](https://github.com/chidiwilliams/buzz/pull/1789) |
| **pyvideotrans** (video translation)<br>20k stars | Russian, Greek and Polish subtitles were cut in the middle of a word. | [#1669](https://github.com/jianchang512/pyvideotrans/pull/1669) |
| **ImageMagick**<br>18k stars | Arabic and Hebrew captions came out as an empty picture. | [#9309](https://github.com/ImageMagick/ImageMagick/pull/9309) |
| **NiceGUI** (web apps in Python)<br>16k stars | Limits for dragging 3D objects failed as soon as they used `Math.max` or another function. | [#6725](https://github.com/zauberzeug/nicegui/pull/6725) |
| **Dozzle** (Docker logs)<br>15k stars | MySQL 8 startup lines were hidden inside the warning before them. | [#5996](https://github.com/amir20/dozzle/pull/5996) |
| **PPSSPP** (PSP emulator)<br>15k stars | The on-screen keyboard could not write many everyday Korean words. | [#23664](https://github.com/hrydgard/ppsspp/pull/23664) |
| **PPSSPP** (PSP emulator)<br>15k stars | Game search was case-sensitive for Cyrillic, Greek and accented letters. | [#23669](https://github.com/hrydgard/ppsspp/pull/23669) |
| **PlantUML** (diagrams from text)<br>13k stars | On a computer in America, timing diagrams showed every date one day early. | [#3185](https://github.com/plantuml/plantuml/pull/3185) |
| **Lutris** (games on Linux)<br>10k stars | "Ведьмак 3" and "Готика 3" got the same ID, so they shared a cover. | [#7149](https://github.com/lutris/lutris/pull/7149) |
| **pi-web** (web UI for a coding agent)<br>9.8k stars | Version 1.10 in a file was shown as 1.1. | [#2409](https://github.com/agegr/pi-web/pull/2409) |
| **pi-web** (web UI for a coding agent)<br>9.8k stars | One click on a switch rewrote an agent's settings file and deleted its comments. | [#2457](https://github.com/agegr/pi-web/pull/2457) |
| **GeoLibre** (maps and GIS)<br>9.5k stars | Form questions in Russian, Chinese or Arabic became columns named `field_2`, `field_3`. | [#4379](https://github.com/opengeos/GeoLibre/pull/4379) |
| **GeoLibre** (maps and GIS)<br>9.5k stars | PDF handouts printed Russian, Chinese and Arabic text as wrong letters. | [#4407](https://github.com/opengeos/GeoLibre/pull/4407) |
| **Luna-Translator**<br>8.7k stars | Downloaded subtitles were cut after "St." and "Dr.", in the middle of a sentence. | [#238](https://github.com/VUILabsAI/Luna-Translator/pull/238) |
| **ACE Music** (AI music)<br>8.6k stars | A song of 1:59.7 was shown as 1:60. | [#345](https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/345) |
| **folium** (maps in Python)<br>7.4k stars | The map with a time slider in the documentation showed January 1970 instead of 2016 to 2019. | [#2537](https://github.com/python-visualization/folium/pull/2537) |
| **folium** (maps in Python)<br>7.4k stars | The time slider showed the day before to readers in America. | [#2543](https://github.com/python-visualization/folium/pull/2543) |
| **LibreCAD** (2D drawings)<br>6.8k stars | Files for laser cutters lost the rotation, size and rows of repeated parts. | [#3467](https://github.com/LibreCAD/LibreCAD/pull/3467) |
| **ZoneMinder** (security cameras)<br>6k stars | A downloaded video showed one recording twice and left out the other when their names matched. | [#9305](https://github.com/ZoneMinder/zoneminder/pull/9305) |
| **ZoneMinder** (security cameras)<br>6k stars | Names of camera groups in Thai, Hindi and Bengali lost their vowels. | [#9354](https://github.com/ZoneMinder/zoneminder/pull/9354) |
| **docx** (Word files in JavaScript)<br>6k stars | Arabic and Hebrew paragraphs from a web page were indented on the wrong side. | [#4076](https://github.com/dolanmiu/docx/pull/4076) |
| **audio.cpp** (speech and audio AI)<br>5.2k stars | Subtitle times were guessed from the length of the text instead of taken from the speech. | [#1962](https://github.com/0xShug0/audio.cpp/pull/1962) |
| **audio.cpp** (speech and audio AI)<br>5.2k stars | Subtitles were split inside numbers such as 1,250,000. | [#1975](https://github.com/0xShug0/audio.cpp/pull/1975) |
| **audio.cpp** (speech and audio AI)<br>5.2k stars | Subtitles lost the minus of -12°C and cut emoji in half. | [#1980](https://github.com/0xShug0/audio.cpp/pull/1980) |
| **gptme** (AI agent)<br>4.6k stars | Chats with Russian or Chinese names were all exported as `-.md`. | [#7599](https://github.com/gptme/gptme/pull/7599) |
| **Excel MCP server**<br>4.4k stars | Text formulas cut one character too many after the letter "ß". | [#409](https://github.com/haris-musa/excel-mcp-server/pull/409) |
| **GTSAM** (robot mapping)<br>3.8k stars | Showing a robot's path froze the program with the default settings. | [#3096](https://github.com/borglab/gtsam/pull/3096) |
| **Traccar** (GPS tracking, web app)<br>1.2k stars | Reports could not be saved to Excel when two vehicles had similar long names. | [#2185](https://github.com/traccar/traccar-web/pull/2185) |
| **Happy Hare** (multi-color 3D printing)<br>1.1k stars | 55.97 seconds was shown as 55.10 in the statistics. | [#1750](https://github.com/moggieuk/Happy-Hare/pull/1750) |

More pull requests are in review.
