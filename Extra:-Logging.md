### Logging
To store log output, just redirect `stderr` to some file.
```bash
bar {
    status_command swayblocks 2> .swayblocks.log
}
```
This also stores whatever your scripts output to stderr. For example if you have the following script:
```py
#!/bin/python
import sys
sys.stderr.write("hello!\n")
```
You will see hello in the log file whenever the script is run. You can also store the actual output with `tee`. For example:
```bash
bar {
    status_command swayblocks | tee output
}
```
You can combine everything if you want that.
```bash
bar {
    status_command mkfifo .swayblocks.pipe;(swayblocks 2> .swayblocks.log < .swayblocks.pipe | tee output &); cat > .swayblocks.pipe
}