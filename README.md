# The website of locnqd/skills

This is the page at <https://locnqd.github.io/skills/>, which introduces the skills in [locnqd/skills](https://github.com/locnqd/skills). It is plain HTML, CSS and JavaScript: there is nothing to build or install, it loads nothing from other websites, and it does not count visitors.

To look at it on your computer, start a small server here, which only your own computer can reach, and open <http://127.0.0.1:8000/skills/>:

```
python3 -m http.server 8000 --bind 127.0.0.1
```

## What to change when the skills change

| What changed | Where |
|---|---|
| A skill is new, gone or renamed | `skills/index.html`, the part `id="skills"`: its row, the number in the heading of its group (`sk-count`), and its star (`sk-star`), which stand in the same order as the rows. In `skills/main.js`: `LEADS` (the names on the four cards), `QS` (the questions) and `RES` (the results) |
| A skill starts only when asked, or no longer | The same row: `data-manual="1"` and the words “Start it yourself”. Its star: `is-manual`. The word “Four” above the list |
| The number of skills | `skills/index.html`: the two descriptions at the top, the first screen, the heading of the part `id="skills"`, and “16 of the 18 skills” under “In a chat app”. The picture `skills/share.png` shows the number too. The filter above the list counts for itself |
| A question or an answer in “Which one to use” | `QS` in `skills/main.js`. The same questions stand as a plain list in `skills/index.html` for visitors without JavaScript |
| An install command | `WAYS` and `PROGS` in `skills/main.js`, and the parts `id="install"` and `id="begin"` in `skills/index.html`. The picture `skills/share.png` shows the main command too |
| The files for chat apps | `APPS` in `skills/main.js`, and `id="app-get"` in `skills/index.html` |
| The levels of `advisor-partner` | `LEVELS` and `THINGS` in `skills/main.js`, and the part `id="levels"` in `skills/index.html` |
| What the skills can’t do | `skills/index.html`, the part `id="limits"` |
| The models that helped | `skills/index.html`, under “Made with the help of” |

## Licences

The page is under the [MIT License](LICENSE). The font Quicksand is under the SIL Open Font License, which lies beside it in `skills/fonts/OFL.txt`. The logos belong to their owners. They only name the programs and do not mean that anybody supports this project.
