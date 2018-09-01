# Configure wiki
first of all enable vbar on your wm, example on i3wm<br/>
edit ~/.config/i3/config
```
bar{
	status_command vbar
}
```
vbar can run without configuration file but isn't usefull<br/>
vbar have some config themes, you can view name with
```
$ ls themes
```
for install theme you can use script, for example i3 theme
```
$ ./theme.install i3
```

## Structure of config
the base of config is in 
```
~/.config/vbar/config
```
you can cange this directory and run vbar with -c
```
bar{
	status_command vbar -c /your/vbar/config
}
```
each module have directory called with same name of module, example default dir for cpu module
```
~/.config/vbar/cpu/config
```
you can change this directory in base config file

## Config Syntax
setting variable:
```
property = value
property = value.value
property = "value"
property = 'value'
```
no multiline settings ar supported on quoted value.<br/>
Comment
```
# this is comment
```
## Base config
after lanch vbar search base config file, this file contains modules you want to load and the common configurations.<br/>
Before select module to load you can specific the common attribute for module, not all window manager support all value but not generate error.
```
color = 0xFF
background = 0x0
border = 0xFFFFFF
min_width = 300
align = center
separator = 1
separator_block_width = 1
markup = 0
```
after setting common attribute can load module<br/>
if module not as in default directory change property before load
```
module.path = ~/.config/vbar/cpu/config
```
now you can load module
```
module.load = cpu
```
## Module config
see wiki page [module]() for configure module
