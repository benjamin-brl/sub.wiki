# What I need for starting ?
## Installation
```sh
pip install -r requirments.txt
```
or
```sh
pip install tkinter langdetect
```

# How to use it ?
## Import SubModule and declare an instance
```py
import Sub
Subtitle = Sub()
```

## Load your subtitles
When you load your subtitles, the method `getSubs` return a tuple of string. Each string is the absolute path of the subtitle in question.
So, either you declare a var of this tuple and work with, like that :
```py
subs = Subtitle.getSubs()
for sub in subs:
   ...
# or directly like that
for sub in Subtitle.getSubs():
   ...
```
or you use the var directly on the class like that :
```py
Subtitle.getSubs()
for sub in Subtitle.subs:
   ...
```
[See what it returns >>](https://github.com/benjamin-brl/sub/wiki/Returns#getsubs)

## Getting information on the subtitle loaded
### Get script info about subtitle
For getting the script info / styles / events (dialogues) section about your subtitle, you need to read the lines of the subtitle with `open()` and `readlines()`
```py
for sub in subs:
   lines = open(sub, "r").readlines()
   scriptinfos = Subtitle.getScriptInfos(lines)
```
[See what it returns >>](https://github.com/benjamin-brl/sub/wiki/Returns#getscriptinfos)

### Get styles about subtitle
```py
for sub in subs:
   lines = open(sub, "r").readlines()
   dialogues = Subtitle.getStyles(lines)
```
[See what it returns >>](https://github.com/benjamin-brl/sub/wiki/Returns#getstyles)

### Get dialogues about subtitle
```py
for sub in subs:
   lines = open(sub, "r").readlines()
   dialogues = Subtitle.getEvents(lines)
```
[See what it returns >>](https://github.com/benjamin-brl/sub/wiki/Returns#getevents)

#### Get Tags on a dialogue line
You can use a method call `getTags()`, but is not appropriate to use it directly, cause is automatically used in the method `getEvents()`.
So if you want to use it, you need to extract the text (with tags) from the lines of dialogue.
```py
...
for line in lines:
   tags = Subtitle.getTags(line)
```
[See what it returns >>](https://github.com/benjamin-brl/sub/wiki/Returns#gettags)

### Get all information about subtitle
This method is the combo of `getEvents()`, `getStyles()`, `getScriptInfos()`
```py
for sub in subs:
   parts = Subtitle.getParts(sub)
```
[See what it returns >>](https://github.com/benjamin-brl/sub/wiki/Returns#getparts)

### Get all information about subtitle with extras like language, size, and others.
```py
for sub in subs:
   infos = Subtitle.getSubInfos(sub)
```
[See what it returns >>](https://github.com/benjamin-brl/sub/wiki/Returns#getsubinfos)