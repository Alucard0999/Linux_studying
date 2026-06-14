>**Bash** - командный интерпритатор, который позволяет пользователю взаимодействовать с системой, выполнять различные команды и скрипты.

CLI (Command Line Interface)
GUI - (graphical user interface)

/        → корень
/etc     → конфиги
/home    → пользователи
/var     → логи


venv/ - установленное окружение (различные библиотеки, пакеты:  bin, var, (python, pip, flask))


==ls== (list) - просто смотрим то, что находится в текущей директории

==ls -lh==   выводит содержимое директории. 

**-l**  подробная информаця о файлах ( права, дата, размер, владельцы)
**-h** меняет размр в читаемый для нас. было 4096, стало 4.0К

```
alucard@alucard999:~/Desktop$ ls -lh
total 12K
drwxrwxr-x 3 alucard alucard 4.0K Apr  3 11:39 DevOpsStudying
drwxrwxr-x 4 alucard alucard 4.0K Mar 30 22:06 mysite
-rwxr--r-- 1 alucard alucard    6 Mar 27 18:24 test.txt

```

==df -h==  - смотрим занятость диска, такой командой вывод будет мусорный. много лишнего

- `tmpfs` → RAM (временные файлы)
- `devtmpfs` → устройства (`/dev`)
- `efivarfs` → UEFI переменные
```
alucard@alucard999:~/Desktop$ df -h
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           3.2G  2.5M  3.2G   1% /run
/dev/nvme0n1p5   96G   30G   61G  33% /
tmpfs            16G   74M   16G   1% /dev/shm
tmpfs           5.0M   20K  5.0M   1% /run/lock
efivarfs        192K  121K   67K  65% /sys/firmware/efi/efivars
/dev/nvme0n1p1   96M   35M   62M  37% /boot/efi
tmpfs           3.2G  148K  3.2G   1% /run/user/1000
alucard@alucard999:~/Desktop$ 

```

==df -h -x tmpfs -x efivarfs==
**-x** (exclude) исключаем что-то. в нашем случае лишние FS
вывод станет чище, только диски.

**я сразу алиас добавил, чтобы сократить команду**
```
alucard@alucard999:~/Desktop$ alias df="df -h -x tmpfs -x efivarfs"
alucard@alucard999:~/Desktop$ df
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p5   96G   30G   61G  33% /
/dev/nvme0n1p1   96M   35M   62M  37% /boot/efi
```

==cd== (change directory) - меняем директорию. например ==cd Desktop==

==cp== (copy) - копировать файл. ==cp original_file new_file==. На место нового файла можно указать новую директорию, если не указывать создастся в той же директории. 
Для копирования папок используется параметр   **-r**   ==cp -r dir1 dir2==

==mv== (move) -  перемещает или переименовывает файл. 
==mv file1 /home/user/Desktop==   переместили файл из текущей директории на рабочий стол
==mv file1.txt file2.txt== переименовали файл

==rm== (remove) -  удаляет файл или папку
==rm file.txt==
==rm -r dir/==  удаляем директорию. -r обязателен
==rm -rf dir/==

==-f ==- не спрашивает подтверждение  
- игнорирует ошибки типа "файл не существует"  
- НЕ даёт прав (permission denied остаётся)


==cat== (concatenate) - выводит содержимое файла
==pwd== (print working directory)  - выводит текущую директорию
==top== (table of processes) - 
==man== (manual)
==ssh== (secure shell) - подключение по удаленному доступу

==ss== (socket statistics)
==ps== (process status)
==grep== - поиск по каким-то параметрам



# fork()
>**fork()** -  системный вызов, который создает новый процесс (копию текущего) со всеми его зависимостями. Новый процесс имеет свой PID, но является дочерним оригинала.

## Зачем он нужен?
Когда ты пишешь:
```ping google.com```

**происходит:**
1. Bash делает `fork()`
2. создаётся дочерний процесс
3. в него загружается новая программа. В этом примере ```ping```



## Что даёт `fork()`

fork() делает копию процесса = готовая среда для запуска

В копии уже есть:
- окружение (`PATH`, переменные)
- файловые дескрипторы (`stdin`, `stdout`, `stderr`)
- текущая директория
- права пользователя

##### Потом `exec()`
fork() → есть копия  
exec() → заменили код на новую программу

**результат:**
- среда осталась
- программа изменилась

# Bin
>Bin - (бинарник) - исполняемый файл, содержащий машинный код, который ЦПУ выполняет напрямую.

/bin/ls
/bin/cp
/bin/bash
/usr/bin/grep
/usr/bin/python3  - интерпретатор для кода


/bin - базовые команды системы.
/usr/bin  - все остальное. как python3 или grep

иногда можно использовать /usr/bin/python3 так как через symlink мы попадем в нужную директорию. Но нужного файла может не быть там,  лучше использовать точный путь.
Узнать можно через  ==command -v python3==

>**symlink (symbolic link)** - файл-указатель, который ссылается на другой файл или директорию