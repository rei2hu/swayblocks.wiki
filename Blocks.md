Each script that you list in your configuration for the property `:name` should output key value pairs separated by `///`. The keys should be something from the [i3bar protocol](https://i3wm.org/docs/i3bar-protocol.html). These key-value groups should then be separated by a newline. swayblocks interprets each line of output as a block. For example, here we have one script output 3 blocks.

```bash
#!/bin/bash

# some logic

echo -n "full_text:$(date)///" # using -n flag so there's no newline
echo "color:#fffff" # here's a new line

echo -n "full_text:another block $SOME_VARIABLE///" # you can have one script output multiple blocks
echo "border:#123456///color:#ff0000" # mainly so they can use different borders or colors

echo "full_text:if you really wanted///short_text:it could be on the same line"
```

If you have already installed swayblocks, take a look at the packaged scripts located in `~/.config/swayblocks/scripts` for more examples.