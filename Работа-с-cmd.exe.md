## Кривая кодировка в `cmd.exe`

Первый способ, динамический: заходим в `cmd.exe`, пишем `chcp 1251`.
Можно создать ярлык с названием `cmd-rus.exe` где-нибудь в `System32/`,
который указывает на `cmd.exe /K chcp 1251`. Второй способ, через реестр: 
`Win + R` → `REG ADD HKCU\Console /v CodePage /t REG_DWORD /d 0x4e3`. 
Последнее число – это идентификатор кодовой страницы (code page). 
Для CP1251 он равен 1251, для UTF-8 – 65001, то есть 0xfde9.

> [Список кодировок и их идентификаторов](http://ss64.com/nt> /chcp.html)

## Утилиты linux в `cmd.exe`

Чтобы иметь возможность пользоваться привычными `cd`, `ls`, `pwd` Во время установки git, появляется следующее окно, где нужно выбрать третий пункт:

![](http://i.imgur.com/UlRcIw3.png)

## Как сменить prompt в `cmd`

Prompt – это подсказка об ожидании ввода, которую выдаёт терминал, когда он готов к вводу команд пользователя.
В Ubuntu это обычно `$`, `#`. Чтобы сменить её в cmd нужно изменить переменную окружения PROMPT:

```bash
set PROMPT=$P$G
set PROMPT=$P:$S
```

* `$P` Путь к текущей директории
* `$G` Знак "больше" >
* `$$` Знак доллара $
* `$S` Пробел

> [Список всех спец. символов](http://www.hanselman.com/blog/ABetterPROMPTForCMDEXEOrCoolPromptEnvironmentVariablesAndANiceTransparentMultiprompt.aspx)

## Как запустить приложение в `cmd`

Первый вариант: переместиться в каталог, где находится приложение, затем запустить его.

```bash
$ cd C:\Program Files\PostgreSQL\9.5\bin
$ C:\Program Files\PostgreSQL\9.5\bin> psql.exe --version
psql (PostgreSQL) 9.5.1
```

Второй вариант: открыть проводник, и в адресной строке ввести cmd:

![](http://i.imgur.com/BvBgw96.png)

Третий вариант: добавить желаемую директорию в PATH.