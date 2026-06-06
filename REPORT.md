# Отчет по лабораторной работе №6
## Пакетирование CMake-проекта с помощью CPack и GitHub Actions

**Студент:** n9s6sstd5h-blip  
**Дата выполнения:** 07.06.2026  
**Репозиторий:** https://github.com/n9s6sstd5h-blip/lab06.git

---

## 1. Подготовка проекта

### 1.1 Получение задания

```bash
git clone https://github.com/tp-labs/lab06.git tasks/lab06
```

В задании требуется настроить пакетирование CMake-проекта и публиковать релизные артефакты в GitHub Releases.

### 1.2 Использование лабораторной работы №5

За основу был взят репозиторий предыдущей лабораторной работы:

```bash
git clone https://github.com/n9s6sstd5h-blip/lab05.git lab05
git clone https://github.com/n9s6sstd5h-blip/lab06.git lab06
```

Из `lab05` перенесен только код, необходимый для сборки приложения `solver`:

```text
formatter_lib/
formatter_ex_lib/
solver_lib/
solver_application/
```

Файлы и директории, относящиеся к прошлым заданиям, не переносились: `banking/`, `tests/`, `hello_world_application/`, `.travis.yml`, `appveyor.yml`.

---

## 2. Настройка CMake

### 2.1 Корневой CMakeLists.txt

Корневой файл описывает проект `lab06`, версию пакета и подключает только необходимые директории:

```cmake
cmake_minimum_required(VERSION 3.14)

project(lab06 VERSION 0.1.0.0 LANGUAGES CXX)

include(GNUInstallDirs)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_subdirectory(formatter_lib)
add_subdirectory(formatter_ex_lib)
add_subdirectory(solver_lib)
add_subdirectory(solver_application)

include(CPackConfig.cmake)
```

### 2.2 Установка только приложения solver

Для пакетов требуется бинарный файл `solver`, поэтому install-правило оставлено только для приложения:

```cmake
install(TARGETS solver
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
```

Библиотеки `formatter`, `formatter_ex` и `solver_lib` используются как статические зависимости при сборке, но отдельно в пакет не устанавливаются.

---

## 3. Настройка CPack

### 3.1 Общие параметры пакета

В файл `CPackConfig.cmake` добавлены имя, версия, описание, контакты и ссылки на лицензию:

```cmake
set(CPACK_PACKAGE_NAME "solver")
set(CPACK_PACKAGE_VENDOR "n9s6sstd5h-blip")
set(CPACK_PACKAGE_CONTACT "n9s6sstd5h-blip <n9s6sstd5h-blip@users.noreply.github.com>")
set(CPACK_PACKAGE_HOMEPAGE_URL "https://github.com/n9s6sstd5h-blip/lab06")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Quadratic equation solver")
set(CPACK_PACKAGE_VERSION "${PROJECT_VERSION}")
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE.txt")
```

### 3.2 DEB

Для Debian-пакета настроены имя, maintainer, секция и автоматическое определение зависимостей:

```cmake
set(CPACK_DEBIAN_PACKAGE_NAME "solver")
set(CPACK_DEBIAN_PACKAGE_MAINTAINER "${CPACK_PACKAGE_CONTACT}")
set(CPACK_DEBIAN_PACKAGE_SECTION "utils")
set(CPACK_DEBIAN_PACKAGE_RELEASE 1)
set(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)
```

### 3.3 RPM

Для RPM-пакета указаны имя, лицензия, группа и changelog:

```cmake
set(CPACK_RPM_PACKAGE_NAME "solver")
set(CPACK_RPM_PACKAGE_LICENSE "Apache-2.0")
set(CPACK_RPM_PACKAGE_GROUP "Applications/System")
set(CPACK_RPM_PACKAGE_RELEASE 1)
set(CPACK_RPM_CHANGELOG_FILE "${CMAKE_CURRENT_SOURCE_DIR}/ChangeLog.md")
```

### 3.4 MSI

Для MSI используется генератор CPack WIX:

```cmake
set(CPACK_WIX_UPGRADE_GUID "9C6029AA-F756-4F96-A3D5-EE70A9D33D56")
set(CPACK_WIX_VERSION 3)
set(CPACK_WIX_PROGRAM_MENU_FOLDER "Solver")
```

В GitHub Actions перед сборкой MSI устанавливается WiX Toolset.

### 3.5 DMG

Для macOS используется генератор `DragNDrop`:

```cmake
set(CPACK_DMG_VOLUME_NAME "solver-${PROJECT_VERSION}")
set(CPACK_DMG_FORMAT "UDZO")
```

---

## 4. Настройка GitHub Actions

### 4.1 Обычная сборка

Workflow `.github/workflows/build.yml` проверяет сборку на нескольких ОС и компиляторах:

```yaml
matrix:
  include:
    - os: ubuntu-latest
      compiler: gcc
      cmake_args: -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++
    - os: ubuntu-latest
      compiler: clang
      cmake_args: -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
    - os: macos-latest
      compiler: clang
      cmake_args: -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
    - os: windows-2022
      compiler: msvc
      cmake_args: -G "Visual Studio 17 2022" -A x64
```

Выбранный компилятор реально управляет конфигурацией CMake через `CC`, `CXX` и параметры `CMAKE_C_COMPILER`, `CMAKE_CXX_COMPILER`.

### 4.2 Релизные пакеты

Релизные job запускаются только для тегов `v*`:

```yaml
if: startsWith(github.ref, 'refs/tags/v')
```

Пакеты собираются так:

```yaml
DEB/RPM: cmake -S . -B _build -DCPACK_GENERATOR="DEB;RPM"
DMG:     cmake -S . -B _build -DCPACK_GENERATOR=DragNDrop
MSI:     cmake -S . -B _build -DCPACK_GENERATOR=WIX
```

После сборки пакеты загружаются в GitHub Release через `gh release upload`. Архивы исходного кода `.tar.gz` и `.zip` GitHub добавляет к релизу автоматически.

---

## 5. Локальная проверка

### 5.1 Сборка и установка

```bash
cmake -S . -B _build -DCMAKE_INSTALL_PREFIX=_install
cmake --build _build
cmake --install _build
```

### 5.2 Запуск приложения

```bash
printf "1 -3 2\n" | ./_install/bin/solver
```

Ожидаемый вывод:

```text
-------------------------
x1 = 1.000000
-------------------------
-------------------------
x2 = 2.000000
-------------------------
```

### 5.3 Проверка состава пакета

```bash
cmake -S . -B _build_tgz -DCMAKE_BUILD_TYPE=Release -DCPACK_GENERATOR=TGZ
cmake --build _build_tgz
cmake --build _build_tgz --target package
tar -tzf _build_tgz/*.tar.gz
```

Содержимое проверочного архива:

```text
solver-0.1.0.0-Darwin-arm64/bin/
solver-0.1.0.0-Darwin-arm64/bin/solver
```

Локальная среда дошла до вызова `hdiutil` при проверке генератора `DragNDrop`, но создание DMG было заблокировано окружением. Полная проверка DEB, RPM, MSI и DMG выполняется в GitHub Actions на соответствующих runner'ах.

---

## 6. Итог

В лабораторной работе №6 выполнены следующие действия:

- репозиторий очищен от файлов предыдущих лабораторных, не нужных для `solver`;
- настроен CPack;
- добавлены параметры для DEB, RPM, MSI и DMG;
- GitHub Actions заменяет Travis/AppVeyor и хранит всю CI/CD-логику в одном месте;
- обычная сборка проверяет ОС и компиляторы;
- релизная сборка по тегу публикует бинарные пакеты в GitHub Releases;
- исходные архивы `.tar.gz` и `.zip` доступны в GitHub Release автоматически.
