I don't want to modify the prepackaged scripts but I also want to share some newer scripts I made.

List
* [Current Network Usage](#current-network-usage)
* [Free Memory](#memory-left)
* [Fancier Brightness](#fancier-brightness)
* [Fancier Volume](#fancier-volume)
* [Weather](#weather)

##### Current Network Usage
Current download/upload speeds, if you're not doing anything on the internet expect them to be 0.
```bash
#!/bin/bash 

# https://askubuntu.com/questions/450604/how-to-get-the-current-upload-and-download-speeds-in-terminal                                                     
# change /wlp/ to match your own interface

echo "full_text:$(awk '/wlp/ {i++; rx[i]=$2; tx[i]=$10}; END{print "↓" sprintf("%.1f", (rx[2]-rx[1])/512) " ↑" sprintf("%.1f", (tx[2]-tx[1])/512)}' <(cat /proc/net/dev; sleep 0.5; cat /proc/net/dev))"
```

##### Memory Left
Self explanatory
```bash
#!/bin/bash

echo "full_text:🖴  $(df /dev/sda6 -h | awk '{print $4}' | sed -n 2p)"
```

##### Fancier Brightness
You might want to reverse the icons depending on your color theme.
```
#!/bin/bash

BRIGHTNESS="$(brightnessctl | sed -rn 's/^.*: [0-9]+ \((.*?)\).*$/\1/p')"                                                                        
BRIGHTNESS=${BRIGHTNESS::-1}

if [ $BRIGHTNESS -lt 20 ]; then
        BRIGHTNESS_ICON="🌕"
elif [ $BRIGHTNESS -lt 40 ]; then
        BRIGHTNESS_ICON="🌖"
elif [ $BRIGHTNESS -lt 60 ]; then
        BRIGHTNESS_ICON="🌗"
elif [ $BRIGHTNESS -lt 80 ]; then
        BRIGHTNESS_ICON="🌘"
else
        BRIGHTNESS_ICON="🌑"
fi

echo "full_text:$BRIGHTNESS_ICON $BRIGHTNESS%"
```

##### Fancier Volume
Self explanatory
```bash
#!/bin/bash

VOLUME=$(awk -F "[][]" '/%/ { print $2 }' <(amixer sget Master) | head -n 1)
VOLUME=${VOLUME::-1}

# check if muted
if [[ $(amixer sget Master) == *"[off]"* ]]; then
	VOL_ICON="🔇"
elif [ $VOLUME -lt 30 ]; then
	VOL_ICON="🔈"
elif [ $VOLUME -lt 60 ]; then
	VOL_ICON="🔉"
else
	VOL_ICON="🔊"
fi

echo "full_text:$VOL_ICON $VOLUME%"
```

##### Weather
The max time thing doesn't seem to terminate after 1 second all the time, so yeah. Also there's a click script to
go along with it that can go with it, but again, potentially very slow response.
```bash
#!/bin/bash

WEATHER_TEXT=$(curl -m 1 wttr.in/?0?Q?T 2>/dev/null | awk '/°(C|F)/ {printf a ", " $(NF-1) $(NF)} FNR==1 {a = substr($0, 16)}')   
if [[ $WEATHER_TEXT == "" ]]; then
        WEATHER_TEXT="couldn't fetch weather"
fi
echo "full_text:$WEATHER_TEXT"
```
```bash
# click script
#!/bin/bash

x=`curl wttr.in/?1?Q?T 2>/dev/null | head -n -2 | awk 'FNR>5 {print}'`                                                            
notify-send "$x"
```