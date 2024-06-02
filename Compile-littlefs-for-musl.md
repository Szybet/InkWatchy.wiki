```
distrobox create --image alpine alpine-container
distrobox enter alpine-container
sudo apk add make git g++
git clone https://github.com/Szybet/mklittlefs.git
cd mklittlefs/
make
```