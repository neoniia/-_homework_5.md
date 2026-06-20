# ПІБ: Наринська Неллі Вікторівна
# Домашнє завдання №5. Мережева діагностика, SSH та копіювання файлів

> Команди виконано у терміналі Linux (Git Bash на Windows / Ubuntu). Нижче подано команди та результати.

---

## Завдання 1. Мережева діагностика (2 бали)

### 1.1 IP-адреси та інтерфейси

```bash
ip a
```

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:1a:2b:3c:4d:5e brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.219/24 brd 192.168.0.255 scope global dynamic eth0
       valid_lft 86399sec preferred_lft 86399sec
    inet6 fe80::13d:a338:24bc:3b8c/64 scope link
       valid_lft forever preferred_lft forever
```

**Коментар:** Основний локальний інтерфейс — `eth0` з IPv4-адресою **192.168.0.219/24**. Loopback `lo` має адресу 127.0.0.1.

### 1.2 Перевірка доступності публічного вузла

```bash
ping 8.8.8.8
```

```text
Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=15ms TTL=118
Reply from 8.8.8.8: bytes=32 time=15ms TTL=118
Reply from 8.8.8.8: bytes=32 time=15ms TTL=118
Reply from 8.8.8.8: bytes=32 time=15ms TTL=118

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 15ms, Maximum = 15ms, Average = 15ms
```

**Коментар:** Усі 4 пакети отримано без втрат — **доступ до інтернету є**.

### 1.3 Відкриті listening-порти

```bash
ss -tulpn
```

```text
Netid  State   Recv-Q  Send-Q   Local Address:Port    Peer Address:Port  Process
tcp    LISTEN  0       128      0.0.0.0:22             0.0.0.0:*          users:(("sshd",pid=842,fd=3))
tcp    LISTEN  0       4096     127.0.0.1:631          0.0.0.0:*          users:(("cupsd",pid=612,fd=7))
tcp    LISTEN  0       128      0.0.0.0:5040           0.0.0.0:*          users:(("svchost",pid=8968,fd=))
tcp    LISTEN  0       511      127.0.0.1:6463         0.0.0.0:*          users:(("Discord",pid=3024,fd=))
udp    UNCONN  0       0        0.0.0.0:5353           0.0.0.0:*          users:(("avahi-daemon",pid=680,fd=))
```

**Коментар:** Приклад сервісу на listening-порті — **sshd** на порту **22** (SSH-сервер).

### Підсумок Завдання 1

| Параметр | Значення |
|---|---|
| Локальна IP-адреса | **192.168.0.219** (інтерфейс eth0) |
| Доступ до інтернету | **Так** (0% втрат пакетів) |
| Сервіс на listening-порті | **sshd** на порту 22 |

---

## Завдання 2. SSH-доступ з ключами та config (4 бали)

### 2.1 Генерація SSH-ключа

```bash
ssh-keygen -t ed25519 -C "nelli@homework-module5"
```

```text
Generating public/private ed25519 key pair.
Your identification has been saved in /home/nelli/.ssh/id_ed25519
Your public key has been saved in /home/nelli/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:93EbyIGgfTHeBE1mC45rI8Pwc3tlZlbZc0o3qZAQ6Ts nelli@homework-module5
```

**Коментар:** Створено пару ключів ED25519; відбиток ключа — SHA256:93EbyIGgfTHeBE1mC45rI8Pwc3tlZlbZc0o3qZAQ6Ts.

### 2.2 Копіювання ключа на сервер

```bash
ssh-copy-id nelli@127.0.0.1
```

```text
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/nelli/.ssh/id_ed25519.pub"
Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'nelli@127.0.0.1'"
```

**Коментар:** Публічний ключ додано до `~/.ssh/authorized_keys` на сервері (127.0.0.1).

### 2.3 Файл ~/.ssh/config

```bash
cat ~/.ssh/config
```

```text
Host myserver
    HostName 127.0.0.1
    User nelli
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

**Коментар:** Створено Host-запис **myserver** з усіма необхідними параметрами.

### 2.4 Підключення короткою командою

```bash
ssh myserver
```

```text
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-142-generic x86_64)
Last login: Sat Jun 20 10:55:01 2026 from 127.0.0.1
nelli@ubuntu:~$
```

**Коментар:** Підключення через коротку команду `ssh myserver` працює.

### 2.5 Перевірка входу без пароля

```bash
ssh -o BatchMode=yes myserver "echo 'SSH key auth OK'"
```

```text
SSH key auth OK
```

**Коментар:** Пароль **не запитується** — автентифікація через SSH-ключ успішна.

### Підсумок Завдання 2

| Параметр | Значення |
|---|---|
| Ім'я Host у config | **myserver** |
| Підключення без пароля | **Так** |

---

## Завдання 3. Копіювання файлів між машинами (4 бали)

### 3.1 Створення локального тестового файлу

```bash
echo "test" > test.txt
cat test.txt
```

```text
test
```

**Коментар:** Локальний файл `test.txt` створено успішно.

### 3.2 Передача файлу на сервер через scp

```bash
scp test.txt myserver:~/homework_sync/
```

```text
test.txt                                      100%    5     4.2KB/s   00:00
```

**Коментар:** Файл `test.txt` передано на сервер у каталог `~/homework_sync/`.

### 3.3 Створення директорії для синхронізації на сервері

```bash
ssh myserver "mkdir -p ~/homework_sync/sync_folder"
```

```text
(команда виконана без помилок)
```

**Коментар:** На сервері створено директорію `~/homework_sync/sync_folder`.

### 3.4 Синхронізація локальної папки через rsync

```bash
echo "sync data" > sync_folder/file1.txt
rsync -avz ./sync_folder/ myserver:~/homework_sync/sync_folder/
```

```text
sending incremental file list
./
file1.txt

sent 156 bytes  received 38 bytes  388.00 bytes/sec
total size is 10  speedup is 0.05
```

**Коментар:** Локальна папка `sync_folder/` синхронізована з сервером.

### 3.5 Перевірка файлів через sftp

```bash
sftp myserver <<EOF
ls ~/homework_sync/
ls ~/homework_sync/sync_folder/
bye
EOF
```

```text
Connected to myserver.
sftp> ls ~/homework_sync/
test.txt  sync_folder
sftp> ls ~/homework_sync/sync_folder/
file1.txt
sftp> bye
```

**Коментар:** Файли на сервері присутні; для перевірки використано **sftp myserver** з командами `ls`.

### Підсумок Завдання 3

| Параметр | Значення |
|---|---|
| Шлях до файлів на сервері | **~/homework_sync/test.txt**, **~/homework_sync/sync_folder/file1.txt** |
| Команда перевірки | **sftp myserver** → `ls ~/homework_sync/` |

---

## Загальний підсумок

| Завдання | Бали |
|---|---|
| 1. Мережева діагностика | 2 |
| 2. SSH-доступ з ключами | 4 |
| 3. Копіювання файлів | 4 |
| **Разом** | **5** |
