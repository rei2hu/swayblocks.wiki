### More scripts
Just some more random scripts.

List
* [Current Network Usage](#current-network-usage)
* [Fancier Brightness](#fancier-brightness)
* [Fancier Volume](#fancier-volume)
* [Free Memory](#free-memory)
* [Weather](#weather)
* [Gmail Notification](#gmail)
* [Alternate Battery](#alternate-battery)
* [Alternate Wifi](#alternate-wifi)
* [Date](#date)
* [Time](#time)

##### Current Network Usage
Current download/upload speeds, if you're not doing anything on the internet expect them to be 0.
```bash
#!/bin/bash                                                   
# change /wlp/ to match your own interface
echo "full_text:$(awk '/wlp/ {i++; rx[i]=$2; tx[i]=$10}; END{print "↓" sprintf("%.1f", (rx[2]-rx[1])/512) " ↑" sprintf("%.1f", (tx[2]-tx[1])/512)}' <(cat /proc/net/dev; sleep 0.5; cat /proc/net/dev))"
echo '{"action":"refresh", "name":""}' > ~/.swayblocks.pipe
```
Due to the sleep, the script will time out. Using refresh will update the output after the timed out message is received.
##### Free memory
How much storage your computer has free.
```bash
#!/bin/bash
echo "full_text:🖴  $(df /dev/sda6 -h | awk '{print $4}' | sed -n 2p)"
```
##### Fancier Brightness
Brightness block where the icon changes depending on the level.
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
Volume block where the icon changes depending on its level.
```bash
#!/bin/bash
VOLUME=$(awk -F "[][]" '/%/ { print $2 }' <(amixer sget Master) | head -n 1)
VOLUME=${VOLUME::-1}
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
This pulls weather information from wttr.in. The main problem is wttr.in is hitting a request limit so it might not work sometimes. Also because it's a request over the internet, it will probably time out, so use refresh.
```bash
#!/bin/bash
WEATHER_TEXT=$(curl wttr.in/?0QT 2>/dev/null | awk '/°(C|F)/ {printf a ", " $(NF-1) $(NF)} FNR==1 {a = substr($0, 16)}')   
if [[ $WEATHER_TEXT == "" ]]; then
        WEATHER_TEXT="couldn't fetch weather"
fi
echo "full_text:$WEATHER_TEXT"
echo '{"action":"refresh", "name":""}' > ~/.swayblocks.pipe
```
##### Gmail
A simple email notification thing. Is having your username and pass in the script secure? I don't know. Also you need to allow less secure apps to access your gmail. You'll get the security alert when the script is first run detailing how to do it. Really you should be using OAuth 2.0. Also I'm using it for 2 emails in this script.
```bash
#!/bin/bash
email="email1@gmail.com"
email2="email2@gmail.com"
pass="password"
pass2="password2"
unread=$(curl -u "$email:$pass" --silent "https://mail.google.com/mail/feed/atom" | sed -rn 's/^.*<fullcount>([0-9]+)<\/fullcount>.*$/\1/p')
if [ "$unread" -gt "0" ]; then
        echo -n "full_text:📬 t$unread///"
        echo -n "border:#AA0000///"
fi
echo "separator:false"
echo "separator_block_width:0"
unread=$(curl -u "$email2:$pass2" --silent "https://mail.google.com/mail/feed/atom" | sed -rn 's/^.*<fullcount>([0-9]+)<\/fullcount>.*$/\1/p')
if [ "$unread" -gt "0" ]; then
        echo -n "full_text:📬 r$unread///"
        echo "border:#AA0000"
else
        echo "full_text:"
fi
```
##### Alternate Battery
A smaller battery block that I've been using
```bash
#!/bin/bash
function rg_color {
        CURRENT=$1 # non decimal (floored)
        TOTAL=$2 # non decimal
        HALF=$(( TOTAL / 2 )) # non decimal (floored)
        RED=255
        GREEN=255
        if [ $CURRENT -gt $HALF ]; then
                # calculate amount of red
                RED=$(( (255 / HALF) * (TOTAL - CURRENT) ))
        else
                # calculate amount of green
                GREEN=$(( (255 / HALF) * (CURRENT) ))
        fi
        RED="$(printf %02X $RED)"
        GREEN="$(printf %02X $GREEN)"
        echo "#$RED${GREEN}00"
}
INFO=$(acpi -b | head -n 1 | sed -rn 's/^.*, (.*?)%, ((.*?):[0-9]{2} )?(.*)$/\1 \3 \4/p')
BATTERY=$(echo $INFO | awk '{print $1}')
if [ "$(echo $INFO | grep charg)" == "" ]; then
        REMAIN=$(echo $INFO | awk '{print $2}')
else
        REMAIN="🔌"
fi
COLOR="$(rg_color $BATTERY 100)"
BATTERY_INFO="🔋 ($BATTERY%) $REMAIN"
echo -n "full_text:$BATTERY_INFO///"
echo "color:$COLOR"
```
##### Alternate Wifi
A smaller wifi block.
```bash
#!/bin/bash
function rg_color {
        CURRENT=$1 # non decimal (floored)
        TOTAL=$2 # non decimal
        HALF=$(( TOTAL / 2 )) # non decimal (floored)
        RED=255
        GREEN=255
        if [ $CURRENT -gt $HALF ]; then
                # calculate amount of red
                RED=$(( (255 / HALF) * (TOTAL - CURRENT) ))
        else
                # calculate amount of green
                GREEN=$(( (255 / HALF) * (CURRENT) ))
        fi
        RED="$(printf %02X $RED)"
        GREEN="$(printf %02X $GREEN)"
        echo "#$RED${GREEN}00"
}
SIGNAL_STR=$(cat /proc/net/wireless | awk 'NR==3 {print $3 00}')
SIGNAL_COLOR=$(rg_color $(printf %.f "$SIGNAL_STR") 70)
SIGNAL_INFO="📶 $SIGNAL_STR"
echo -n "full_text:$SIGNAL_INFO///"
echo "color:$SIGNAL_COLOR"
```
##### Time
Simpler time block.
```bash
#!/bin/bash
echo "full_text:⏰ $(date '+%R') "
```
##### Date
Simple date block.
```bash
#!/bin/bash
echo "full_text:📅 $(date '+%a %D')"
```