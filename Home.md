Debian Jessie:
```
sudo apt-get update
sudo apt-get install check cmake llvm-3.5 clang-3.5 libboost-dev \
libclang-dev mesa-common-dev
```

DSP: DPROJECT=hawking
```
sudo apt-get install binutils-dev libsqlite3-dev
```

```
git clone https://github.com/RobertCNelson/shamrock.git
cd shamrock/
git checkout origin/v0.9-jessie-llvm-3.5 -b tmp
```

```
mkdir shamrock_build
cd shamrock_build
cmake -DCMAKE_BUILD_TYPE=Debug ~/shamrock
make
sudo make install
```