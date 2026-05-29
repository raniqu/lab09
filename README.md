# Отчет к лабораторной работе 9

## Что сделано
Создан релиз на GitHub и загрузить в него артефакты.


## Добавление CPack в CMakeLists.txt

```
arina@debian:~/raniqu/workspace/projects/lab09$ tail -15 CMakeLists.txt
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
    RUNTIME DESTINATION bin
)

install(DIRECTORY include/ DESTINATION include)

include(InstallRequiredSystemLibraries)
set(CPACK_PACKAGE_NAME "print")
set(CPACK_PACKAGE_VERSION "0.1.0.0")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Static C++ library for printing")
set(CPACK_GENERATOR "TGZ")
set(CPACK_SOURCE_GENERATOR "TGZ")
set(CPACK_SOURCE_IGNORE_FILES ".git/; _build/; .github/; .gitignore; CMakeLists.txt.user;")
include(CPack)
```
## Сборка Source-пакета через CPack

```
cmake -H. -B_build -DCPACK_GENERATOR="TGZ"
cmake --build _build --target package
ls -la _build/*.tar.gz
```
## Создание и пуш тега

```
git add .
git commit -m "add CPack config"
git push origin main
git tag v0.1.0.0
git push origin main --tags
```

```
arina@debian:~/raniqu/workspace/projects/lab09$ git tag -l
v0.1.0.0
```

## Создание релиза через GitHub CLI

```
gh release create v0.1.0.0 --title "libprint" --notes "my first release"
```

## Создание бинарного архива вручную

```
arina@debian:~/raniqu/workspace/projects/lab09$ mkdir -p package/lib package/include
arina@debian:~/raniqu/workspace/projects/lab09$ cp _build/libprint.a package/lib/
arina@debian:~/raniqu/workspace/projects/lab09$ cp include/*.hpp package/include/
arina@debian:~/raniqu/workspace/projects/lab09$ cd package
arina@debian:~/raniqu/workspace/projects/lab09/package$ tar -czf ../print-0.1.0.0-Linux-x86_64.tar.gz *
arina@debian:~/raniqu/workspace/projects/lab09/package$ cd ..
arina@debian:~/raniqu/workspace/projects/lab09$ ls -la print-*.tar.gz
-rw-r--r-- 1 arina arina 1245 May 29 05:48 print-0.1.0.0-Linux-x86_64.tar.gz
```
## Загрузка артефактов в релиз

```
arina@debian:~/raniqu/workspace/projects/lab09$ gh release upload v0.1.0.0 print-0.1.0.0-Linux-x86_64.tar.gz --clobber
Successfully uploaded 1 asset to v0.1.0.0
arina@debian:~/raniqu/workspace/projects/lab09$ gh release view v0.1.0.0
v0.1.0.0
raniqu released this about 22 minutes ago

  my first release


Assets
print-0.1.0.0-Linux-x86_64.tar.gz  1.21 KiB
print-0.1.0.0-Source.tar.gz        62.22 KiB

View on GitHub: https://github.com/raniqu/lab09/releases/tag/v0.1.0.0
```
## Проверка скачивания артефакта

```
arina@debian:~/raniqu/workspace/projects/lab09$ wget https://github.com/raniqu/lab09/releases/downl
oad/v0.1.0.0/print-0.1.0.0-Linux-x86_64.tar.gz
--2026-05-29 05:50:02--  https://github.com/raniqu/lab09/releases/download/v0.1.0.0/print-0.1.0.0-Linux-x86_64.tar.gz
Resolving github.com (github.com)... 140.82.121.3
Connecting to github.com (github.com)|140.82.121.3|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://release-assets.githubusercontent.com/github-production-release-asset/1252444136/9af798a8-2556-4c6d-a176-7563398d10e0?sp=r&sv=2018-11-09&sr=b&spr=https&se=2026-05-29T16%3A45%3A51Z&rscd=attachment%3B+filename%3Dprint-0.1.0.0-Linux-x86_64.tar.gz&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2026-05-29T15%3A45%3A08Z&ske=2026-05-29T16%3A45%3A51Z&sks=b&skv=2018-11-09&sig=B%2B52%2FMQpjlELxwSkX1IG0h4BKSeuupiqqqaFbvWcmJg%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc4MDA3MDEwMiwibmJmIjoxNzgwMDY5ODAyLCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ._BvriWRXyn-ZoDm1p5XCdaODRXliSERt-lAT5t7ubp0&response-content-disposition=attachment%3B%20filename%3Dprint-0.1.0.0-Linux-x86_64.tar.gz&response-content-type=application%2Foctet-stream [following]
--2026-05-29 05:50:02--  https://release-assets.githubusercontent.com/github-production-release-asset/1252444136/9af798a8-2556-4c6d-a176-7563398d10e0?sp=r&sv=2018-11-09&sr=b&spr=https&se=2026-05-29T16%3A45%3A51Z&rscd=attachment%3B+filename%3Dprint-0.1.0.0-Linux-x86_64.tar.gz&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2026-05-29T15%3A45%3A08Z&ske=2026-05-29T16%3A45%3A51Z&sks=b&skv=2018-11-09&sig=B%2B52%2FMQpjlELxwSkX1IG0h4BKSeuupiqqqaFbvWcmJg%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc4MDA3MDEwMiwibmJmIjoxNzgwMDY5ODAyLCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ._BvriWRXyn-ZoDm1p5XCdaODRXliSERt-lAT5t7ubp0&response-content-disposition=attachment%3B%20filename%3Dprint-0.1.0.0-Linux-x86_64.tar.gz&response-content-type=application%2Foctet-stream
Resolving release-assets.githubusercontent.com (release-assets.githubusercontent.com)... 185.199.111.133, 185.199.110.133, 185.199.108.133, ...
Connecting to release-assets.githubusercontent.com (release-assets.githubusercontent.com)|185.199.111.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1245 (1.2K) [application/octet-stream]
Saving to: ‘print-0.1.0.0-Linux-x86_64.tar.gz.1’

print-0.1.0.0-Linux-x86_ 100%[=================================>]   1.22K  --.-KB/s    in 0s

2026-05-29 05:50:03 (48.6 MB/s) - ‘print-0.1.0.0-Linux-x86_64.tar.gz.1’ saved [1245/1245]

arina@debian:~/raniqu/workspace/projects/lab09$ tar -ztf print-0.1.0.0-Linux-x86_64.tar.gz
include/
include/print.hpp
lib/
lib/libprint.a
```
## Релиз v0.1.0.0 успешно создан
В релиз загружены:

1) print-0.1.0.0-Source.tar.gz (Source-архив от CPack)
2) print-0.1.0.0-Linux-x86_64.tar.gz (бинарный архив с библиотекой)
