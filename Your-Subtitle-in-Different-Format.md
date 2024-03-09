# Requirements
For convert subtitle in other format, you need to use the method `getParts` or `getSubInfos` beforehand.
You also need to import the module Convert from converter.
```py
from converter import Convert
Subtitle = Sub()
for sub in Subtitle.getSubs():
   infos = Subtitle.getSubInfos(sub)
   # or
   parts = Subtitle.getParts(sub)
   ...
```

# Convert elements
## Color
### ASS to Hexadecimal
- `&HBBGGRRAA` --> `#RRGGBBAA`
- `&HBBGGRR&` --> `#RRGGBB`
- `&HAA` --> `0..255`
```py
hex_color = Convert.ASScolor2Hex(ass_color)
```

### Hexadecimal to ASS
- `#RRGGBBAA` --> `&HBBGGRRAA`
- `#RRGGBB` --> `&HBBGGRR&`
- `00..FF` --> `&HAA`
```py
ass_color = Convert.Hexcolor2ASS(hex_color)
```

## Timecode
### ASS to “standard”
- `0:00:00.00` --> `00:00:00.000`
- `10:00:00.00` --> `10:00:00.000`
```py
std_timecode = Convert.ASStc2time(ass_timecode)
```

### “standard” to SRT
- `00:00:00.000` --> `00:00:00,000`
```py
srt_timecode = Convert.time2SRTtc(std_timecode)
```

### “standard” to ASS
- `00:00:00.000` --> `0:00:00.00`
- `10:00:00.000` --> `10:00:00.00`
```py
ass_timecode = Convert.time2ASStc(std_timecode)
```

# Convert in other format
## SRT
```py
Convert.toSRT(parts, dir, title)
# or
Convert.toSRT(infos["parts"], dir, title)
```

## ASS
```py
Convert.toASS(parts, dir, title, dim)
# or
Convert.toASS(infos["parts"], dir, title, dim)
```