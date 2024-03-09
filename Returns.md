# GetSubs
```py
('C:\Users\Benjamin\Documents\exemple.ass', 'E:\path\to\the\ass\files\another_exemple.ass', ...)
```

# GetScriptInfos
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

# GetStyles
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

# GetEvents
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
      "Tags": {
         "u": 1,
         "c": "#000000",
         "3c": "#000000",
         "fn": "Bahnschrift Condensed"
      }
   },
   "2": {
      "Layer": 0,
      "Start": "00:00:03.980",
      "End": "00:00:05.000",
      "Style": "Credit",
      "Name": "",
      "MarginL": 0,
      "MarginR": 0,
      "MarginV": 0,
      "Effect": "",
      "Text": "Hello everyone.",
      "Tags": {
         "blur": 2,
         "fs": 84,
         "pos": {
            "x": 230,
            "y": 1120
         }
      }
   },
   "3": {
      "Layer": 0,
      "Start": "00:00:07.980",
      "End": "00:00:09.280",
      "Style": "Espagna",
      "Name": "",
      "MarginL": 0,
      "MarginR": 0,
      "MarginV": 0,
      "Effect": "",
      "Text": "Hola a todos.",
      "Tags": {
         "b": 1,
         "K": [
            29, // I'm not happy with the tags for karaoke,
            21, // so I'm sure they'll change them and that
            40  // will have an impact on "Text".
         ]
      }
   },
   "4": {
      "Layer": 0,
      "Start": "00:00:11.980",
      "End": "00:00:13.280",
      "Style": "Boo",
      "Name": "",
      "MarginL": 0,
      "MarginR": 0,
      "MarginV": 0,
      "Effect": "",
      "Text": "Boo!",
      "Tags": {
         "an": 5,
         "fscx": 100,
         "fscy": 100,
         "t": {
            "t1": 0,
            "t2": 0,
            "accel": 500,
            "tags": {
               "fscx": 100,
               "fscy": 100
            }
         }
      }
   },
   "5": {
      "Layer": 0,
      "Start": "00:00:14.000",
      "End": "00:00:15.000",
      "Style": "NoTag",
      "Name": "",
      "MarginL": 0,
      "MarginR": 0,
      "MarginV": 0,
      "Effect": "",
      "Text": "No Tag ?!",
      "Tags": {}
   }
}
```

# GetSubInfos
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
      },
   }
}
```