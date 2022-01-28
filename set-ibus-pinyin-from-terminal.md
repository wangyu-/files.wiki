Tested with xfce4.   

Gnome 3 doesn't seem to work, since it doesn't respect the `xprofile` in step 2.

### 1. install
```sudo apt install ibus ibus-pinyin```

### 2. set xprofile

```
export GTK_IM_MODULE=ibus
export XMODIFIERS=@im=ibus
export QT_IM_MODULE=ibus
ibus-daemon -drx
```
save the above to ~/.xprofile

you need to restart or  re-login x before next step

### 3. set ibus 

run cmd to dump conf:
```
dconf dump /desktop/ibus/ > ibus.dconf
```
the ibus.dconf should look like:
```
[general]
preload-engines=['xkb:us::eng']
version='1.5.22'

```
add pinyin manually by text editor
```
[general]
preload-engines=['xkb:us::eng','pinyin']
version='1.5.22'

```

run cmd to load conf:
```
dconf load /desktop/ibus/ < ibus.dconf
```

you need to restart or  re-login x before next step

### 4. test it working

open chrome
try to type something on a textbox,  it's still english

now press `<win>+<space>`  or(`<cmd>+<space>` on mac)

type something random, then you can see chinese
