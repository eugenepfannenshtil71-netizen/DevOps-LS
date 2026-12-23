## 1. Полный хеш и комментарий коммита, хеш которого начинается на aefea

Команда:

```bash

git show --no-patch --pretty=oneline aefea

```

## 2. 

### Какому тегу соответствует коммит `85024d3`

```bash
git tag --contains 85024d3

v0.12.23
v0.12.24
v0.12.25
v0.12.26
v0.12.27
v0.12.28
v0.12.29
v0.12.30
v0.12.31

```

### Сколько родителей у коммита b8d720? Напишите их хеши.

```bash
git show --no-patch --pretty=%P b8d720


56cd7859e05c36c06b56d013b55a252d0bb7e158 9ea88f22fc6269854151c571162c5bcf958bee2b

```

### Перечислите хеши и комментарии всех коммитов, которые были сделаны между тегами v0.12.23 и v0.12.24

```bash

git log --oneline v0.12.23..v0.12.24

33ff1c03bb (tag: v0.12.24) v0.12.24
b14b74c493 [Website] vmc provider links
3f235065b9 Update CHANGELOG.md
6ae64e247b registry: Fix panic when server is unreachable
5c619ca1ba website: Remove links to the getting started guide's old location
06275647e2 Update CHANGELOG.md
d5f9411f51 command: Fix bug when using terraform login on Windows
4b6d06cc5d Update CHANGELOG.md
dd01a35078 Update CHANGELOG.md
225466bc3e Cleanup after v0.12.23 release

```


### Найдите коммит, в котором была создана функция func providerSource, её определение в коде выглядит так: func providerSource(...) (вместо троеточия перечислены аргументы).

```bash

git log -S 'func providerSource(' --oneline --all


8c928e8358 main: Consult local directories as potential mirrors of providers

### Все коммиты, в которых была изменена функция globalPluginDirs

git log -G 'globalPluginDirs' --oneline --all

7c4aeac5f3 stacks: load credentials from config file on startup (#35952)

```


### Кто автор функции synchronizedWriters?

```bash

git log -S 'synchronizedWriters' --oneline --all

bdfea50cc8 remove unused
fd4f7eb0b9 remove prefixed io

```
