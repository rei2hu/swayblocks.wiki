To store log output, just redirect `stderr` to some file.

```bash
bar {
    status_command swayblocks 2> .swayblocks.log
}
```