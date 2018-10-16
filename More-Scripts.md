I don't want to modify the prepackaged scripts but I also want to share some newer scripts I made.

List
* [Current Network Usage](#current-network-usage)
* [Free Memory](#memory-left)
* [Fancier Brightness](#fancier-brightness)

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

