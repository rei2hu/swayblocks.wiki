Due to the flexibility of swayblocks, namely it doesn't care what you throw at it as long as it's not malformed and has the information it needs, you can hide your own variables in the program by using the custom `set` event. For example, we can create a timer block by attaching hidden properties like so:
```py
#!/bin/python

import sys, json, os, time

click_info = json.loads(sys.argv[1])
block_statuses = json.loads(sys.argv[2])
block_status = block_statuses[int(click_info["instance"])]

with open(os.path.expanduser("~/.swayblocks.pipe"), "w") as fifo:
    sys.stderr.write(json.dumps(block_status) + "\n")
    # we can append secret variables to the block states
    if "_timer" in block_status:
        duration = block_status["_timer"]
    else:
        duration = 10
        block_status["_timer"] = 10
        block_status["_paused"] = True

    if click_info["button"] == 1 and block_status["_paused"]: # need sleep stuff to come after or else race conditions
        block_status["full_text"] = block_status["full_text"][:-1] # remove the p
        block_status["_paused"] = False
    if click_info["button"] == 3 and not block_status["_paused"]: # right click to pause the timer
        block_status["full_text"] += "p"
        block_status["_paused"] = True
    elif click_info["button"] == 4 and block_status["_paused"]: # scroll wheel to modify timer when paused
        duration += 1
        block_status["_timer"] = duration
        block_status["full_text"] = str(duration) + "p"
    elif click_info["button"] == 5 and block_status["_paused"]:
        duration -= 1
        block_status["_timer"] = duration
        block_status["full_text"] = str(duration) + "p"
    elif click_info["button"] == 100 and not block_status["_paused"]: # a custom button used to decrement the timer
        duration -= 1
        block_status["_timer"] = duration
        block_status["full_text"] = str(duration)

    fifo.write("{\"action\":\"set\", \"name\":\"~/.config/swayblocks/scripts/testblock\", \"key\":\"content\", \"value\":%s}" % json.dumps(json.dumps(block_status)))
    fifo.write("\n")
    fifo.write("{\"action\":\"refresh\", \"name\":\"\"}")
    fifo.write("\n")
    fifo.flush()

    if duration > 0 and click_info["button"] == 100 and not block_status["_paused"]:
        time.sleep(1)
        fifo.write("{\"button\": 100, \"name\":\"~/.config/swayblocks/scripts/testblock\", \"instance\": 0}")
        fifo.write("\n")
    elif click_info["button"] == 1:
        fifo.write("{\"button\": 100, \"name\":\"~/.config/swayblocks/scripts/testblock\", \"instance\": 0}")
        fifo.write("\n")
```
Notice that we are also taking advantage of the ability to fake clicks to make the script call itself over and over again. To get this to work, make a testblock script with the following content:
```bash
#!/bin/bash

echo "full_text:10"
echo '{"action":"disable", "name":"~/.config/swayblocks/scripts/testblock"}' > ~/.swayblocks.pipe
```