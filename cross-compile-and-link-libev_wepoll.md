cross compile and link libev_wepoll (on linux)

## get the cross compile toolchain

```
sudo apt install mingw-w64
```

## configure and cross compile
```
cd ~/libev-mingw
./configure --host=x86_64-w64-mingw32 --prefix=/home/wangyu/mingw_opt/
make
make install
```

## link the compiled lib
```
cd ~/tinyPortMapper
x86_64-w64-mingw32-g++-posix   -o tinymapper_wepoll.exe       -I. main.cpp log.cpp common.cpp fd_manager.cpp -std=c++11 -Wall -Wextra -Wno-unused-variable -Wno-unused-parameter -Wno-missing-field-initializers  -ggdb -static -O2   -DNO_LIBEV_EMBED -D_WIN32 -lev -lws2_32 -isystem ~/mingw_opt/include -L~/mingw_opt/lib
```


## alternative way  (install wepoll lib directly into the search directory of mingw) (need root)

```
cd ~/libev-mingw
./configure --host=x86_64-w64-mingw32 --prefix=/usr/x86_64-w64-mingw32/
```
```
make
sudo make install
x86_64-w64-mingw32-g++-posix   -o tinymapper_wepoll.exe       -I. main.cpp log.cpp common.cpp fd_manager.cpp -std=c++11 -Wall -Wextra -Wno-unused-variable -Wno-unused-parameter -Wno-missing-field-initializers  -ggdb -static -O2   -DNO_LIBEV_EMBED -D_WIN32 -lev -lws2_32
```

## to build 32bit version
```
./configure --host=i686-w64-mingw32 --prefix=/usr/i686-w64-mingw32/
```