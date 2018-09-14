After installing `swayblocks`, the directory `~/.config/swayblocks/` should be created. In this, you will find sample scripts and a `config.exs` file.

##### config.exs
This file is used to configure the behavior of each block. Take a look at it and you will see a list of maps, where each map describes the behavior of a group of blocks. I say a group of blocks because a single script can output multiple
blocks if needed. Let's take a look at the configuration for one block

```exs
%{
  :name => "~/.config/swayblocks/scripts/cmus",
  :time => 1000,
  :click => "~/.config/swayblocks/scripts/click/pause",
  :default => %{
    "separator_block_width" => 25,
    "color" => "#44ffff"
  }
}
```

Here, we see several properties. These apply to all blocks that the script will describe.
* `:name` - the location of the script that print out block info
* `:time` - the interval for which these blocks will update
* `:click` - the location of the script that will be called when the blocks are clicked
* `:default` - default options for the blocks

Also not shown here are
* `:status` - 1 if the block is updating itself, 0 if it is not
* `:content` - a list of strings which represent the info for each block in this group

##### Default
The default field is a map where properties will be pulled from if they are not output from the script. For example with
```exs
:default => %{
  "full_text" => "bottom text",
  "color" => "#ff0000"
}
```
If a block in this group does not have `full_text` or `color` properties, those values will end up being what is defined in `:default`; in this case "bottom text" and "#ff0000", respectively. The default is applied to all blocks that are output from the named script. Take a look at the [i3bar protocol](https://i3wm.org/docs/i3bar-protocol.html) for a list of properties that you can set.