# Общие требования
* Поддерживаемые операционные системы: Linux, MS Windows XP/7/10
* Необходимое ПО: tcl/tk 8.6, plotchart-2.0.2
* Бинарную сборку для Windows можно взять с https://github.com/evlad/nnacs_binaries
* Каталоги для установленного ПО NNACS и для рабочих файлов должны быть заданы в переменных окружения NNACSSYSDIR и NNACSUSERDIR соответственно

# Последовательность действий при установке на MS Windows
1. Запустить vcredist_x86.exe, со всем согласиться и установить (если прежде не была установлена более новая версия Visual Studio c++ 2010 Redistributable x86)
2. Установить tcl/tk 8.6, запустив ActiveTcl.exe и не меняя настроек по умолчанию (инсталлятор можно взять с https://www.activestate.com/products/tcl/downloads/)
3. Установить plotchart-2.0.2, запустив plotchart.bat в каталоге, где расположен plotchart-2.0.2.zip
4. Распаковать готовый к инсталляции бинарный пакет в каталог с:\nnacs (например, https://github.com/evlad/nnacs_binaries/blob/master/NNACS-1.8.2-win32.zip)
5. Создать каталог для рабочих файлов c:\labworks
6. Установить переменные окружения. Пример для Windows 10: **Панель управления > Учетные записи пользователей > Учетные записи пользователей**; ссылка слева **Изменение переменных среды**. Тоже самое, но быстро: Win+R, sysdm.cpl, вкладка **Дополнительно**, кнопка **Переменные среды**. Надо ввести две новые переменные среды пользователя:
```
NNACSSYSDIR=C:\NNACS
NNACSUSERDIR=C:\labworks
```

Пакет NNACS готов к использованию!

# Структура каталогов на диске MS Windows
```
c:\
  labworks\
    User\
      001\
      002\
      ..
  nnacs\
    bin\
      nnacs.tcl
    labworks\
      Examples\
    lib\
      exfuncs\
    scripts\
    templates\
```