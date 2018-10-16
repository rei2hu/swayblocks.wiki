I don't want to modify the prepackaged scripts but I also want to share some newer scripts I made.

List
* [Current Network Usage](#current-network-usage)
* [Free Memory](#memory-left)
##### Current Network Usage
```bash
#!/bin/bash 

# https://askubuntu.com/questions/450604/how-to-get-the-current-upload-and-download-speeds-in-terminal                                                     
# change /wlp/ to match your own interface

echo "full_text:$(awk '/wlp/ {i++; rx[i]=$2; tx[i]=$10}; END{print "↓" sprintf("%.1f", (rx[2]-rx[1])/512) " ↑" sprintf("%.1f", (tx[2]-tx[1])/512)}' <(cat /proc/net/dev; sleep 0.5; cat /proc/net/dev))"
```

##### Memory Left
```bash
#!/bin/bash

echo "full_text:🖴  $(df /dev/sda6 -h | awk '{print $4}' | sed -n 2p)"
```


