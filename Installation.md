# Установка

## Windows
1. Установите зависимости через `vcpkg`:
   ```bash
   vcpkg install sdl2 sdl2-image
   ```
2. Соберите проект:
   ```bash
   cmake -B build -S .
   cmake --build build
   ```

## Linux
```bash
sudo apt install libsdl2-dev libsdl2-image-dev
mkdir build && cd build
cmake .. && make
```