[![Build](https://github.com/n9s6sstd5h-blip/lab06/actions/workflows/build.yml/badge.svg)](https://github.com/n9s6sstd5h-blip/lab06/actions/workflows/build.yml)

## Laboratory work VI

Лабораторная работа посвящена пакетированию CMake-проекта с помощью CPack.

Репозиторий содержит только код, необходимый для сборки приложения `solver` и его зависимостей:

- `formatter_lib`
- `formatter_ex_lib`
- `solver_lib`
- `solver_application`

## Build locally

```sh
cmake -S . -B _build -DCMAKE_INSTALL_PREFIX=_install
cmake --build _build
cmake --install _build
```

## Run

```sh
printf "1 -3 2\n" | ./_install/bin/solver
```

## Create packages locally

```sh
cmake -S . -B _build -DCMAKE_BUILD_TYPE=Release
cmake --build _build --config Release
cmake --build _build --target package
```

On release tags GitHub Actions builds and publishes:

- `DEB` on Ubuntu
- `RPM` on Ubuntu
- `MSI` on Windows
- `DMG` on macOS
