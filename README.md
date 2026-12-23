# Лабораторная работа № 4 — файловая система Linux

**Дисциплина:** операционные системы.

## Цель работы

Изучить структуру файловой системы Linux, управление пользователями и группами, права доступа, inode, жёсткие и символические ссылки.

## Результаты работы

В Ubuntu созданы пользователи `alice`, `bob`, `eva` и группа `developers`. В группу входят alice и bob, право использования sudo предоставлено только alice из трёх новых пользователей.

Настроены права каталогов в `/opt/project`:

| Каталог | Владелец | Группа | Права |
|---|---|---|---|
| project | alice | developers | 755 |
| src | alice | developers | 775 |
| logs | alice | developers | 770 |
| public | alice | developers | 755 |
| tmp | root | root | 1777 |

Проверка доступа к каталогам (просмотр / проход / создание, где + — разрешено, − — запрещено):

| Каталог | alice | bob | eva |
|---|---|---|---|
| src | + / + / + | + / + / + | + / + / − |
| logs | + / + / + | + / + / + | − / − / − |
| public | + / + / + | + / + / − | + / + / − |
| tmp | + / + / + | + / + / + | + / + / + |

Корневая файловая система — ext4, доступно 8,6 ГиБ. Размер проекта после выполнения работы — 32 КиБ.

## Инструкция по запуску и воспроизведению

Для выполнения необходима учебная виртуальная машина с Ubuntu/Debian, Bash и административным доступом через sudo. Отдельная программа не запускается: эксперименты выполняются командами терминала. Команды рассчитаны на первый запуск в чистой учебной среде, где указанные пользователи, группа и каталог проекта ещё не существуют.

### 1. Просмотр файловой системы

```bash
pwd
ls -la /
lsblk -f
df -hT /
```

### 2. Создание пользователей, группы и каталогов

```bash
for u in alice bob eva; do
  sudo useradd -m -s /bin/bash "$u"
done
sudo groupadd developers
sudo usermod -aG developers alice
sudo usermod -aG developers bob
sudo usermod -aG sudo alice
sudo passwd alice

sudo mkdir -p /opt/project/{src,logs,public,tmp}
sudo chown alice:developers /opt/project{,/src,/logs,/public}
sudo chown root:root /opt/project/tmp
sudo chmod u=rwx,g=rx,o=rx /opt/project
sudo chmod 775 /opt/project/src
sudo chmod 770 /opt/project/logs
sudo chmod 755 /opt/project/public
sudo chmod 1777 /opt/project/tmp
ls -ld /opt/project /opt/project/*
```

При выполнении `passwd` нужно дважды ввести учебный пароль alice.

### 3. Проверка прав доступа

```bash
for u in alice bob eva; do
  id "$u"
  sudo -l -U "$u"
  sudo -iu "$u" bash -c '
    whoami
    for d in src logs public tmp; do
      echo "=== $d ==="
      ls -a "/opt/project/$d"
      (cd "/opt/project/$d" && pwd)
      touch "/opt/project/$d/check_$(whoami).txt" && echo CREATED
    done'
done

sudo -iu alice bash -c 'echo "Project information" > /opt/project/public/info.txt; chmod 644 /opt/project/public/info.txt'
sudo -iu bob cat /opt/project/public/info.txt
sudo -iu bob bash -c 'echo "New text" >> /opt/project/public/info.txt'
```

Bob может читать info.txt, но не изменять его. Сообщения об отказе в доступе при запрещённых операциях являются ожидаемыми.

### 4. Проверка sticky bit

```bash
for u in alice bob eva; do
  sudo -iu "$u" touch "/opt/project/tmp/$u.txt"
done
sudo -iu alice bash -c 'cd /opt/project/tmp; rm -f bob.txt; mv bob.txt bob_renamed.txt'
sudo -iu bob bash -c 'cd /opt/project/tmp; rm -f eva.txt; mv eva.txt eva_renamed.txt'
sudo -iu eva bash -c 'cd /opt/project/tmp; rm -f alice.txt; mv alice.txt alice_renamed.txt'

for u in alice bob eva; do
  sudo -iu "$u" rm -v "/opt/project/tmp/$u.txt"
done
ls -ld /tmp /opt/project/tmp
```

Удаление и переименование чужих файлов запрещены, удаление собственных разрешено.

### 5. Проверка ссылок и работа с файлами

Перейти в сеанс alice:

```bash
sudo -iu alice
```

Внутри этого сеанса выполнить:

```bash
cd /opt/project/src
echo "Original text" > original.txt
ln original.txt hard.txt
ln -s original.txt soft.txt
ls -li original.txt hard.txt soft.txt
stat original.txt hard.txt soft.txt
echo "Added through hard link" >> hard.txt
cat original.txt hard.txt soft.txt
rm original.txt
cat hard.txt
cat soft.txt
ls -li hard.txt soft.txt

cd /opt/project/public
nano example.txt
```

В nano ввести текст, сохранить его (Ctrl+O, Enter), выйти (Ctrl+X). Затем выполнить:

```bash
cat example.txt
less example.txt
```

Выйти из less клавишей q и продолжить:

```bash
mkdir work_tmp
cp example.txt work_tmp/
mv work_tmp/example.txt work_tmp/copy.txt
rm work_tmp/copy.txt
rmdir work_tmp
file example.txt
mv example.txt example.jpg
file example.jpg
stat example.jpg
exit
```

В исходном административном сеансе:

```bash
sudo du -sh /opt/project
df -hT /opt/project
```

## Вывод

В ходе работы освоено управление пользователями, группами и правами доступа. Подтверждено, что sticky bit ограничивает удаление чужих файлов, жёсткая ссылка сохраняет доступ к данным после удаления исходного имени, а символическая ссылка становится нерабочей. Переименование текстового файла в example.jpg не изменяет его фактический тип (ASCII text).
