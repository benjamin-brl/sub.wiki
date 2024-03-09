# getSubs
```py
('C:\Users\Benjamin\Documents\exemple.ass', 'E:\path\to\the\ass\files\another_exemple.ass', ...)
```

# getScriptInfos
```json
{
   "Title": "Default Aegisub File",
   "ScriptType": "v4.00+",
   "WrapStyle": 0,
   "ScaledBorderAndShadow": "yes",
   "YCbCr Matrix": "None",
   "PlayResX": 1280,
   "PlayResY": 720
}
```

# getStyles
```json
{
   "Default": {
      "Fontname": "Arial",
      "Fontsize": 48,
      "PrimaryColour": "#FFFF00",
      "SecondaryColour": "#000000",
      "OutlineColour": "#000000",
      "BackColour": "#000000",
      "Bold": 0,
      "Italic": "-1",
      "Underline": 0,
      "StrikeOut": 0,
      "ScaleX": 100,
      "ScaleY": 100,
      ...
   },
   ...
}
```

# getEvents
```json
{
   "1": {
      "Layer": 0,
      "Start": "00:00:00.000",
      "End": "00:00:02.000",
      "Style": "Default",
      "Name": "",
      "MarginL": 0,
      "MarginR": 0,
      "MarginV": 0,
      "Effect": "",
      "Text": "Bonjour tout le monde.",
      "Tags": {}
   },
   ...
}
```

# getTags
```json
{
   "u": 1,
   "c": "#000000",
   "alpha": "#00",
   "fn": "Bahnschrift Condensed",
   "blur": 2,
   "fs": 84,
   "pos": {
      "x": 230,
      "y": 1120
   },
   "K": [
      29, // I'm not happy with the tags for karaoke,
      21, // so I'm sure they'll change them and that
      40  // will have an impact on "Text".
   ],
   "an": 5,
   "fscx": 100,
   "fscy": 100,
   "t": {
      "t1": 0,
      "t2": 0,
      "accel": 500,
      "tags": {
         "fscx": 50,
         "fscy": 50
      }
   }
}
```

# getParts
```json
{
   "Script Info": {
      ...
   },
   "Styles": {
      ...
   },
   "Events": {
      ...
   }
}
```

# getSubInfos
```json
{
   "name": "exemple",
   "ext": ".ass",
   "lang": {
      "en": 0.6,
      "fr": 0.3
   },
   ...
   "parts": {
      "Script Info": {
         ...
      },
      "Styles": {
         ...
      },
      "Events": {
         ...
      }
   }
}
```