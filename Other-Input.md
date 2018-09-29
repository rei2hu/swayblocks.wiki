You can now change the state of blocks without relying on click events, however this requires the use of a named pipe as a kind of funnel, so first you need to change your `status_command`.

```bash
bar {
  status_command mkfifo .swayblocks.pipe;(swayblocks<.swayblocks.pipe &);cat>.swayblocks.pipe
}
```

Here, we create a pipe, make swayblocks take input from it and pipe the original input into the pipe with `cat`.

To keep things simple, I've decided that you should send JSON to the pipe because you'll be sharing it with like the click events. For your JSON input, there are two necessary keys, `action` and `name`.

Right now, there are 5 actions: `update`, `enable`, `disable`, `set`, and `setdefaultkey`. Note that these are all lowercase.

#### Update
Sending an `update` action to the pipe will force the block to update.

```bash
echo '{"action":"update", "name":"~/.config/swayblocks/scripts/battery"}' > ~/.swayblocks.pipe 
```

#### Enable/Disable
Sending an `enable` action to the pipe will set its `:status` to 1, which means it will update itself when its time comes.

```bash
echo '{"action":"enable", "name":"~/.config/swayblocks/scripts/cmus"}' > ~/.swayblocks.pipe 
```

Disable will do the opposite. Do note that this just stops the block from updating and does not remove the block.

#### Set
`set` is kind of the all powerful action which let's you modify any part of the state of the program. First, I will lay out the general structure of the state of each block (this may look familiar if you're familiar with the [Configuration](https://github.com/rei2hu/swayblocks/wiki/Configuration) section):

```elixir
%{
  :click => "", # the click event,
  :time => 999_999, # the interval to refresh the block,
  :left => 1, # the time until this block will be refreshed,
  :status => 1, # whether the block is updating itself or not,
  :content => ["{}"], # the actual content of the block (list of encoded/stringified json),
  :default => %{}, # a map of default options that will be applied to all blocks in this script
}
```

This time, you want to send a `key` and `value` along with the other 2 keys. For example, we don't want to see the brightness block anymore so we set its `:content` to `["{}"]`

```bash
echo '{"action":"set", "name":"~/.config/swayblocks/scripts/brightness", "key":"content", "value":["{}"]}' > ~/.swayblocks.pipe 
```

Follow up with a `disable` action and this block won't ever show up again until you `enable` it. Or maybe you want to use a different script when the block is clicked

```bash
echo '{"action":"set", "name":"~/.config/swayblocks/scripts/brightness", "key":"click", "value":"~/some/new/click/handling/script}' > ~/.swayblocks.pipe 
```

#### SetDefaultKey
It would be annoying to constantly send an entire block of json with `set` to modify the defaults for a block, so I added `setdefaultkey`. This modifies one key from the [i3bar protocol](https://i3wm.org/docs/i3bar-protocol.html) and will either add or set the key to what is specified. You will need to send a `key` and `value` like in `set`. For example, we can make some blocks' borders flash red with the following lines:

```bash
echo '{"action":"setdefaultkey", "name":"~/.config/swayblocks/scripts/cmus", "key": "border", "value": "#ff0000"}' > ~/.swayblocks.pipe
echo '{"action":"update", "name":"~/.config/swayblocks/scripts/cmus"}' > ~/.swayblocks.pipe
sleep 1
echo '{"action":"setdefaultkey", "name":"~/.config/swayblocks/scripts/cmus", "key": "border", "value": "#333333"}' > ~/.swayblocks.pipe
echo '{"action":"update", "name":"~/.config/swayblocks/scripts/cmus"}' > ~/.swayblocks.pipe
```

It's nice for click feedback or something I guess, which is the main reason I added it.

#### Caveats
One thing to note is that I look for the `button` key to determine whether or not the input is a click, so you can fake clicks by sending json with `name` and `button` keys; for example this will make the bar think the `cmus` block was left clicked even though all the information that is usually in a click event is not there.

```bash
echo '{"button":"1", "name":"~/.config/swayblocks/scripts/cmus"}' > ~/.swayblocks.pipe 
```

Also, trying to set the leftover time won't actually work because it will not touch the internal timer.