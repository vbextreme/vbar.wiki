# Window Manager wiki
## i3wm
for enable vbar as status command for i3wm<br/>
edit ~/.config/i3/config
```
bar{
	status_command vbar
}
```
if you not have installed vbar<br/>
edit ~/.config/i3/config
```
bar{
	status_command /home/user/where/vbar/build/vbar
}
```

## dwm
for enable vbar as status command for dwm<br/>
edit ~/.xinitrc
```
vbar &
exec dwm
```
use full path if you not have installed<br/>
simple test without edit<br/>
```
$ cd /home/user/where/vbar/build
$ ./vbar
```

