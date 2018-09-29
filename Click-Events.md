When you click a block, it will execute the script defined in the `:click` property if there is any. It will also pass along the click info as the first argument to the script. You can take advantage of that to determine which action to take. Finally, the block will update itself after executing the script. For example, look at one of the packaged scripts `volctrl`.

```js
#!/bin/node

const clickInfo = JSON.parse(process.argv[2]);
const { execSync } = require('child_process');
switch (clickInfo.button) {
	
	case 1: // primary
		execSync('amixer set Master 10%+')
		break;
	case 2: // middle
		execSync('amixer set Master toggle')
		break;
	case 3: // right
		execSync('amixer set Master 10%-')
		break;
	case 4: // wheel up
		execSync('amixer set Master 3%+')
		break;
	case 5: // wheel down
		execSync('amixer set Master 3%-')
		break;	
}
```

Here's another example with a bash script

```bash
#!/bin/bash           
                                                                                                
BUTTON=$(echo $1 | jshon -e button -u)
if [ $BUTTON == 1 ]; then
    cmus-remote -p
    echo '{"action":"update", "name":"~/.config/swayblocks/scripts/cmus"}' > ~/.swayblocks.pipe
    echo '{"action":"enable", "name":"~/.config/swayblocks/scripts/cmus"}' > ~/.swayblocks.pipe
elif [ $BUTTON == 3 ]; then
    cmus-remote -U
    echo '{"action":"update", "name":"~/.config/swayblocks/scripts/cmus"}' > ~/.swayblocks.pipe
    echo '{"action":"disable", "name":"~/.config/swayblocks/scripts/cmus"}' > ~/.swayblocks.pipe
elif [ $BUTTON == 4 ]; then
    cmus-remote -n
elif [ $BUTTON == 5 ]; then
    cmus-remote -r
fi
```

What are these echos? Take a look at the [Other Input section](https://github.com/rei2hu/swayblocks/wiki/Other-Input) to find out.