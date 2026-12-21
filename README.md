# Лабораторна робота 1. DNS

| Поле | Значення |
|---|---|
| ПІБ | Михайлов Кирилл |
| Група | ІПЗ 2.01 |
| Ідентифікатор (`sNN`) | `se-201-20` |
| Дата виконання | 21.12.2026 |
| Середовище | GitHub Codespaces, Docker, Ubuntu 24.04 |
| Версія `dig` | DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu |

## Параметри варіанта

| Параметр | Значення |
|---|---|
| `$TTL`, с | 120 |
| TTL запису SOA, с | 15 |
| Поле `minimum` SOA, с | 90 |
| Псевдонім (CNAME на `www`) | `files` |
| Другий хост і його TTL, с | `beta`, 25 |
| Пріоритет MX | 40 |
| Токен TXT | `lab-token=86332828` |
| Ім'я для завдання 5 | `new-eblbg.se-201-20.lab` |

## Завдання 1. Складові URI

### 1.1. Розбір

| № | scheme | userinfo | host | port | path | query | fragment |
|---|---|---|---|---|---|---|---|
| 1 | http | — | www.se-201-20.lab | 80 (за замовч.) | /orders/archive | sort=43&from=asc | section-2 |
| 2 | http | — | files.se-201-20.lab | 80 (явно) | /archive/ | sort=%D0%BA%D0%B8%D1%97%D0%B2 | — |
| 3 | http | user:pass | beta.se-201-20.lab | 80 (за замовч.) | /orders | — | section-2 |
| 4 | https | — | www.se-201-20.lab | 4443 | /orders/../archive | — | — |
| 5 | mailto | — | — | — | admin@se-201-20.lab | subject=orders | — |

| № | Ім'я, що запитується в DNS | Заголовок `Host` | Ціль запиту (request target) |
|---|---|---|---|
| 1 | www.se-201-20.lab | www.se-201-20.lab | /orders/archive?sort=43&from=asc |
| 2 | files.se-201-20.lab | files.se-201-20.lab | /archive/?sort=%D0%BA%D0%B8%D1%97%D0%B2 |
| 3 | beta.se-201-20.lab | beta.se-201-20.lab | /orders |
| 4 | www.se-201-20.lab | www.se-201-20.lab:4443 (якби з'єднання встановилося) | /archive (після нормалізації, якби з'єднання встановилося) |
| 5 | — (під час доставки пошти можливий MX-запит до se-201-20.lab) | — | — |

Декодоване значення параметра URI 2: `київ`.

URI 5 має схему mailto без компонента authority, тому адреса після mailto: є шляхом URI. Символ @ розділяє локальну частину поштової адреси та поштовий домен, а не userinfo і host URI.

### 1.2. Перевірка (після завдання 3)

Команди:

```bash
curl -v 'http://www.se-201-20.lab/orders/archive?sort=43&from=asc#section-2'
curl -v 'http://files.se-201-20.lab:80/archive/?sort=%D0%BA%D0%B8%D1%97%D0%B2'
curl -v 'http://user:pass@beta.se-201-20.lab/orders#section-2'
```

Фрагменти виводу:

```text
> GET /orders/archive?sort=43&from=asc HTTP/1.1
> Host: www.se-201-20.lab
> User-Agent: curl/8.5.0
> Accept: */*
< HTTP/1.1 200 OK
server: web-a
Host: www.se-201-20.lab
request URI: /orders/archive?sort=43&from=asc
path: /orders/archive
query: sort=43&from=asc
client: 10.53.1.1
```

```text
> GET /archive/?sort=%D0%BA%D0%B8%D1%97%D0%B2 HTTP/1.1
> Host: files.se-201-20.lab
> User-Agent: curl/8.5.0
> Accept: */*
< HTTP/1.1 200 OK
server: web-a
Host: files.se-201-20.lab
request URI: /archive/?sort=%D0%BA%D0%B8%D1%97%D0%B2
path: /archive/
query: sort=%D0%BA%D0%B8%D1%97%D0%B2
client: 10.53.1.1
```

```text
> GET /orders HTTP/1.1
> Host: beta.se-201-20.lab
> Authorization: Basic dXNlcjpwYXNz
> User-Agent: curl/8.5.0
> Accept: */*
< HTTP/1.1 200 OK
server: web-b
Host: beta.se-201-20.lab
request URI: /orders
path: /orders
query:
client: 10.53.1.1
```

Декодування Authorization:

```bash
echo 'dXNlcjpwYXNz' | base64 -d
```

```text
user:pass
```

URI 4:

```bash
curl -v --connect-timeout 5 'https://www.se-201-20.lab:4443/orders/../archive'
```

```text
* Host www.se-201-20.lab:4443 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:4443...
* connect to 10.53.0.80 port 4443 from 10.53.1.1 port 36408 failed: Connection refused
* Failed to connect to www.se-201-20.lab port 4443 after 1 ms: Couldn't connect to server
curl: (7) Failed to connect to www.se-201-20.lab port 4443 after 1 ms: Couldn't connect to server
```

DNS успішно визначив IP-адресу. Помилка виникла на етапі TCP-з'єднання, до початку TLS.

```bash
curl -s 'http://www.se-201-20.lab/orders/../archive'
curl -s --path-as-is 'http://www.se-201-20.lab/orders/../archive'
```

| Запит | `request URI`, отриманий сервером | `path`, отриманий сервером |
|---|---|---|
| звичайний | /archive | /archive |
| `--path-as-is` | /orders/../archive | /archive |

Фрагмент URI після # не надсилається серверу. Порт 80 у Host не зазначено, бо він стандартний для HTTP. У URI 3 облікові дані передано в Authorization у кодуванні Base64. У звичайному запиті curl нормалізує шлях, а з --path-as-is передає його без змін. Вебсервер у другому випадку сам нормалізував шлях.

## Завдання 2. Проходження ієрархії вручну

```bash
dig @10.53.0.2 ns.se-201-20.lab A +norec
dig @10.53.0.3 ns.se-201-20.lab A +norec
dig @10.53.1.1 ns.se-201-20.lab A +norec
```

Фрагменти відповідей (root і TLD повторно перевірені в кінці роботи):

```text
=== 10.53.0.2 ===
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 51597
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2
lab.             172800 IN NS ns1.nic.lab.
ns1.nic.lab.      172800 IN A  10.53.0.3
=== 10.53.0.3 ===
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 45640
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2
se-201-20.lab.     3600 IN NS ns.se-201-20.lab.
ns.se-201-20.lab.  3600 IN A  10.53.1.1
=== 10.53.1.1 ===
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 36367
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1
;; ANSWER SECTION:
ns.se-201-20.lab.  120 IN A 10.53.1.1
;; AUTHORITY SECTION:
se-201-20.lab.     120 IN NS ns.se-201-20.lab.
```

| Сервер | status | flags | ANSWER | AUTHORITY | ADDITIONAL |
|---|---|---|---|---|---|
| 10.53.0.2 | NOERROR | qr | 0 | lab. NS ns1.nic.lab. | ns1.nic.lab. A 10.53.0.3 |
| 10.53.0.3 | NOERROR | qr | 0 | se-201-20.lab. NS ns.se-201-20.lab. | ns.se-201-20.lab. A 10.53.1.1 |
| 10.53.1.1 | NOERROR | qr aa | ns.se-201-20.lab. A 10.53.1.1 | se-201-20.lab. NS ns.se-201-20.lab. | — |

У лічильник ADDITIONAL у заголовку також входить псевдозапис OPT.

Вивід `dig ns.se-201-20.lab A +trace`:

```text
.                 86103 IN NS a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 0 ms
lab.              172800 IN NS ns1.nic.lab.
;; Received 117 bytes from 10.53.0.2#53(a.root-servers.net) in 80 ms
se-201-20.lab.     3600 IN NS ns.se-201-20.lab.
;; Received 103 bytes from 10.53.0.3#53(ns1.nic.lab) in 39 ms
ns.se-201-20.lab.   120 IN A 10.53.1.1
se-201-20.lab.      120 IN NS ns.se-201-20.lab.
;; Received 103 bytes from 10.53.1.1#53(ns.se-201-20.lab) in 0 ms
```

Ланцюжок збігається з ручним проходженням.

| Запит | TTL запису NS | Прапорець aa | Секція, у якій міститься NS |
|---|---:|---|---|
| dig @10.53.0.3 se-201-20.lab NS +norec | 3600 | ні | AUTHORITY |
| dig @10.53.1.1 se-201-20.lab NS +norec | 120 | так | ANSWER |

1. Відповіді root і TLD є відсиланнями: секція ANSWER порожня, а AUTHORITY містить запис NS наступної зони.
2. Це glue-запис A. Без нього виникла б проблема пошуку IP-адреси сервера імен, який розташований усередині делегованої зони.
3. Авторитативною є копія NS із сервера 10.53.1.1: він обслуговує саму зону, тому у відповіді є aa. TLD містить делегування.

## Завдання 3. Заповнення власної зони

Додано шість записів згідно з карткою. Serial збільшено з 2026122101 до 2026122102.

Вивід `zone-reload`:

```text
zone se-201-20.lab/IN: loaded serial 2026122102
OK
zone reload queued
```

Команди перевірки:

```bash
dig @10.53.1.1 www.se-201-20.lab A +norec
dig @10.53.1.1 files.se-201-20.lab CNAME +norec
dig @10.53.1.1 mail.se-201-20.lab A +norec
dig @10.53.1.1 se-201-20.lab MX +norec
dig @10.53.1.1 se-201-20.lab TXT +norec
dig @10.53.1.1 beta.se-201-20.lab A +norec
```

| Запис | status | Прапорець aa | Значення в ANSWER | TTL | Відповідає картці |
|---|---|---|---|---:|---|
| www A | NOERROR (перевірка через A-запит псевдоніма) | так | 10.53.0.80 | 120 | так |
| files CNAME | NOERROR (A-запит псевдоніма) | так | www.se-201-20.lab. | 120 | так |
| mail A | окремий status не зафіксовано; A є в ADDITIONAL відповіді MX | — | 10.53.0.80 (ADDITIONAL) | 120 | так за значенням |
| @ MX | NOERROR | так | 40 mail.se-201-20.lab. | 120 | так |
| @ TXT | NOERROR | так | "lab-token=86332828" | 120 | так |
| beta A | NOERROR | так | 10.53.0.81 | 25 | так |

Порівняння відповідей резолвера та власного сервера:

```bash
dig files.se-201-20.lab
dig @10.53.1.1 files.se-201-20.lab +norec
dig se-201-20.lab MX
dig @10.53.1.1 se-201-20.lab MX +norec
```

```text
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
files.se-201-20.lab. 120 IN CNAME www.se-201-20.lab.
www.se-201-20.lab.   120 IN A     10.53.0.80
;; Query time: 41 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)

;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2
;; ANSWER SECTION:
files.se-201-20.lab. 120 IN CNAME www.se-201-20.lab.
www.se-201-20.lab.   120 IN A     10.53.0.80
;; AUTHORITY SECTION:
se-201-20.lab. 120 IN NS ns.se-201-20.lab.
;; ADDITIONAL SECTION:
ns.se-201-20.lab. 120 IN A 10.53.1.1

;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
se-201-20.lab. 120 IN MX 40 mail.se-201-20.lab.

;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3
;; ANSWER SECTION:
se-201-20.lab. 120 IN MX 40 mail.se-201-20.lab.
;; AUTHORITY SECTION:
se-201-20.lab. 120 IN NS ns.se-201-20.lab.
;; ADDITIONAL SECTION:
mail.se-201-20.lab. 120 IN A 10.53.0.80
ns.se-201-20.lab.   120 IN A 10.53.1.1
```

| Запит | flags | ANSWER (кількість, типи) | AUTHORITY | ADDITIONAL | TTL, с |
|---|---|---|---|---|---|
| files через resolver-a | qr rd ra | 2: CNAME, A | 0 | 0 + OPT | 120 |
| files через 10.53.1.1 | qr aa | 2: CNAME, A | 1: NS | 1: A + OPT | 120 |
| MX через resolver-a | qr rd ra | 1: MX | 0 | 0 + OPT | 120 |
| MX через 10.53.1.1 | qr aa | 1: MX | 1: NS | 2: A + OPT | 120 |

Резолвер підтримує рекурсію (rd, ra), власний сервер відповідає авторитативно (aa) та надає додаткові записи своєї зони.

Після тимчасового додавання `@ IN CNAME www` команда zone-check повернула:

```text
dns_master_load: /lab/zone/se-201-20.lab.zone:21: se-201-20.lab: CNAME and other data
zone se-201-20.lab/IN: loading from master file /lab/zone/se-201-20.lab.zone failed: CNAME and other data
zone se-201-20.lab/IN: not loaded due to errors.
```

Після видалення тимчасового запису:

```text
zone se-201-20.lab/IN: loaded serial 2026122102
OK
```

1. SOA має TTL 15 с, beta — 25 с, усі інші записи — 120 с за директивою $TTL.
2. При A-запиті псевдоніма ANSWER містить CNAME та A цільового імені.
3. CNAME не може співіснувати з іншими звичайними записами того самого імені. У корені зони вже існують SOA, NS, MX і TXT.

## Завдання 4. TTL і видимість змін

```bash
dig www.se-201-20.lab +noall +answer
sleep 5
dig www.se-201-20.lab +noall +answer
```

```text
www.se-201-20.lab. 120 IN A 10.53.0.80
www.se-201-20.lab. 115 IN A 10.53.0.80
```

**Прогноз:** якщо в момент зміни залишок TTL дорівнює R, то час появи нової адреси приблизно t_зміни + R. Максимальна затримка — 120 с, якщо запис тільки потрапив до кешу.

У файлі зони адресу www змінено на 10.53.0.81, serial — на 2026122103. До zone-reload старий запис ще доступний:

```text
10.53.0.80
```

Залишок R, час зміни та перевірка на авторитативному сервері:

```text
11:27:50
www.se-201-20.lab. 120 IN A 10.53.0.80
zone se-201-20.lab/IN: loaded serial 2026122103
OK
zone reload queued
11:27:50
10.53.0.81
```

Очікуваний час: 11:27:50 + 120 с = 11:29:50.

Команди спостереження:

```bash
while true; do
  ip=$(dig +short www.se-201-20.lab)
  echo "$(date +%T) $ip"
  [ "$ip" = "10.53.0.81" ] && break
  sleep 2
done
curl -s http://www.se-201-20.lab/
```

```text
11:27:50 10.53.0.80
11:27:52 10.53.0.80
11:29:47 10.53.0.80
11:29:49 10.53.0.80
11:29:51 10.53.0.81
```

Рядок curl: `server: web-b`.

| Час зміни | Очікуваний час | Спостережений час | Виміряна затримка, с | Прогноз, с |
|---|---|---|---:|---:|
| 11:27:50 | 11:29:50 | 11:29:51 | 121 | 120 |

1. Різниця в одну секунду пояснюється інтервалом опитування 2 с та часом обробки запиту.
2. Максимальна тривалість зберігання старої адреси в звичайному кеші — 120 с, якщо зміна відбулася одразу після кешування.
3. Для TTL 86400 с треба заздалегідь зменшити TTL, дочекатися спливання старого TTL, змінити адресу і зберігати старий сервер доступним на перехідний період.

## Завдання 5. Негативне кешування

**Прогноз:** T_neg = min(TTL SOA, minimum SOA) = min(15, 90) = 15 с.

До перезавантаження зони:

```bash
dig @10.53.1.1 new-eblbg.se-201-20.lab +norec +noall +comments +authority
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 47446
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
;; AUTHORITY SECTION:
se-201-20.lab. 15 IN SOA ns.se-201-20.lab. admin.se-201-20.lab. 2026122103 3600 600 86400 90
```

Запит через resolver-a, створення запису та перевірка:

```text
11:33:32
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 14488
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
;; AUTHORITY SECTION:
se-201-20.lab. 15 IN SOA ns.se-201-20.lab. admin.se-201-20.lab. 2026122103 3600 600 86400 90
zone se-201-20.lab/IN: loaded serial 2026122104
OK
zone reload queued
11:33:32
10.53.0.80
```

```bash
while true; do
  s=$(dig new-eblbg.se-201-20.lab +noall +comments | grep -o 'status: [A-Z]*')
  echo "$(date +%T) $s"
  [ "$s" = "status: NOERROR" ] && break
  sleep 2
done
```

```text
11:33:32 status: NXDOMAIN
11:33:34 status: NXDOMAIN
11:33:47 status: NXDOMAIN
11:33:49 status: NOERROR
```

| Негативну відповідь закешовано | Запис створено | Ім'я резолвиться через resolver-a | Виміряно, с | Прогноз, с |
|---|---|---|---:|---:|
| 11:33:32 | 11:33:32 | 11:33:49 | 17 | 15 |

1. Запису, якого не існує, немає, тому його TTL не можна використати. Для негативної відповіді TTL визначає SOA зони.
2. TTL у AUTHORITY дорівнює 15 с, що збігається з TTL SOA, бо minimum = 90 с, а вибирається менше значення.
3. Скрипт одразу після створення може знову отримати NXDOMAIN із кешу. Треба повторити перевірку після спливання негативного TTL або для перевірки стану зони звернутися безпосередньо до авторитативного сервера.

## Завдання 6. Затримка пошуку імені

**Прогноз**

| Ім'я | Перший запит | Повторний запит |
|---|---|---|
| A: нове ім'я у власній зоні | власний сервер | кеш |
| B: нове ім'я в зоні lab. | TLD | кеш |
| C: ім'я в неіснуючому TLD | root | кеш |
| D: www після перезапуску | root, TLD, власний сервер | кеш |

```bash
A=y$RANDOM.se-201-20.lab
B=x$RANDOM.lab
C=x$RANDOM.zz$RANDOM
for n in "$A" "$B" "$C"; do
  echo "=== $n ==="
  dig "$n" | grep 'Query time'
  dig "$n" | grep 'Query time'
done
```

```text
=== y6962.se-201-20.lab ===
;; Query time: 1 msec
;; Query time: 0 msec
=== x3183.lab ===
;; Query time: 39 msec
;; Query time: 0 msec
=== x15890.zz7532 ===
;; Query time: 80 msec
;; Query time: 0 msec
```

Для D резолвер перезапущено двічі: перед вимірюванням dig та перед вимірюванням curl, щоб очистити кеш.

```bash
docker compose -f stand/compose.yaml restart resolver-a
sleep 5
docker exec dnslab-se-201-20-1 dig www.se-201-20.lab | grep 'Query time'
docker exec dnslab-se-201-20-1 dig www.se-201-20.lab | grep 'Query time'
docker compose -f stand/compose.yaml restart resolver-a
sleep 5
docker exec dnslab-se-201-20-1 curl -so /dev/null -w '%{time_namelookup}\n' http://www.se-201-20.lab/
```

```text
;; Query time: 401 msec
;; Query time: 0 msec
0.405019
```

| Ім'я | Перший запит, мс | Повторний, мс | Сервери, до яких звернувся резолвер |
|---|---:|---:|---|
| A | 1 | 0 | власний (є в журналі) |
| B | 39 | 0 | TLD (є в журналі) |
| C | 80 | 0 | root (за характером запиту і виміряним часом) |
| D | 401 | 0 | root, TLD, власний (є в журналах) |

time_namelookup = 0.405019 с, тобто 405.019 мс.

Фрагменти журналів (час та поля запиту):

```text
root:
21-Dec-2026 11:41:16.945 ... (.) query: . IN NS ... (10.53.0.2)
21-Dec-2026 11:41:17.026 ... (a.root-servers.net) query: a.root-servers.net IN A ... (10.53.0.2)
21-Dec-2026 11:41:17.106 ... (www.se-201-20.lab) query: www.se-201-20.lab IN AAAA ... (10.53.0.2)
21-Dec-2026 11:41:17.106 ... (www.se-201-20.lab) query: www.se-201-20.lab IN A ... (10.53.0.2)
tld:
21-Dec-2026 11:39:10.116 ... (x3183.lab) query: x3183.lab IN A ... (10.53.0.3)
21-Dec-2026 11:41:10.908 ... (www.se-201-20.lab) query: www.se-201-20.lab IN A ... (10.53.0.3)
21-Dec-2026 11:41:17.227 ... (www.se-201-20.lab) query: www.se-201-20.lab IN AAAA ... (10.53.0.3)
21-Dec-2026 11:41:17.227 ... (www.se-201-20.lab) query: www.se-201-20.lab IN A ... (10.53.0.3)
se-201-20:
21-Dec-2026 11:39:10.079 ... (y6962.se-201-20.lab) query: y6962.se-201-20.lab IN A ... (10.53.1.1)
21-Dec-2026 11:41:10.948 ... (www.se-201-20.lab) query: www.se-201-20.lab IN A ... (10.53.1.1)
21-Dec-2026 11:41:17.267 ... (www.se-201-20.lab) query: www.se-201-20.lab IN AAAA ... (10.53.1.1)
21-Dec-2026 11:41:17.267 ... (www.se-201-20.lab) query: www.se-201-20.lab IN A ... (10.53.1.1)
```

1. За рядком A власний сервер додає близько 1 мс, за B TLD — близько 39–40 мс, за C root — близько 80 мс. Це оцінки часу запиту з урахуванням мережі й обробки. У D додаткові запити після очищення кешу, зокрема первинне звернення до root, збільшують загальну затримку понад просту суму трьох серверів.
2. Нове ім'я належить відомій делегованій зоні. Записи NS та адреса авторитативного сервера вже є у кеші.
3. Під час першого відкриття кожен новий домен потребує DNS-пошуку. Це збільшує затримку; паралельні запити можуть частково її приховати.

## Завдання 7. Інцидент: зупинка власного сервера

**Прогноз:** після закінчення TTL звичайний резолвер не зможе оновити запис і поверне помилку або тайм-аут. Повторні спроби можуть збільшити час відповіді. Resolver-b у режимі serve-stale зможе повернути попередню адресу.

```bash
dig @10.53.0.53 beta.se-201-20.lab +noall +answer
dig @10.53.0.54 beta.se-201-20.lab +noall +answer
named-stop
date +%T
sleep 35
```

```text
beta.se-201-20.lab. 25 IN A 10.53.0.81
beta.se-201-20.lab. 25 IN A 10.53.0.81
11:42:34
```

```bash
for s in 10.53.0.53 10.53.0.53 10.53.0.54; do
  echo "=== $s ==="
  time dig @$s beta.se-201-20.lab +tries=1 +timeout=30 +noall +comments +answer
done
```

```text
=== 10.53.0.53 ===
;; no servers could be reached
real    0m30.040s
=== 10.53.0.53 ===
;; communications error to 10.53.0.53#53: timed out
;; no servers could be reached
real    0m30.044s
=== 10.53.0.54 ===
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 7361
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
beta.se-201-20.lab. 30 IN A 10.53.0.81
real    0m1.821s
```

| Запит | status або тайм-аут | ANSWER, TTL | real |
|---|---|---|---|
| resolver-a, перший | тайм-аут | — | 30.040 с |
| resolver-a, другий | тайм-аут | — | 30.044 с |
| resolver-b | NOERROR | 10.53.0.81, 30 с | 1.821 с |

```bash
named-start
date +%T
while true; do
  ip=$(dig @10.53.0.53 beta.se-201-20.lab +short +tries=1 +timeout=3)
  echo "$(date +%T) $ip"
  [ "$ip" = "10.53.0.81" ] && break
  sleep 2
done
```

```text
11:44:59
11:44:59 10.53.0.81
```

Перевірка після завдання:

```bash
dig @10.53.1.1 se-201-20.lab SOA +norec +short
```

```text
ns.se-201-20.lab. admin.se-201-20.lab. 2026122104 3600 600 86400 90
```

### Постмортем

1. Авторитативний DNS-сервер зони se-201-20.lab було зупинено.
2. Resolver-a не надав відповідь після спливання TTL, resolver-b повернув попередню адресу.
3. Зупинка — 11:42:34; відновлення — 11:44:59; тривалість 145 с. Запити через resolver-a завершилися тайм-аутом, через resolver-b отримано відповідь за 1.821 с.
4. Звичайний кеш допомагає лише до спливання TTL, а serve-stale дозволяє повертати застарілі дані за недоступності сервера.
5. Варто забезпечити резервний авторитативний сервер, моніторинг доступності та обережне використання serve-stale.

1. Resolver-b повернув TTL 30 с. Це TTL застарілої відповіді, щоб клієнт перевірив її знову через короткий час.
2. Обидва запити повернули тайм-аут приблизно через 30 с. Резолвер намагається отримати актуальний запис, але авторитативний сервер недоступний; dig припиняє очікування за заданим тайм-аутом.
3. У цьому експерименті ім'я знову резолвилося одразу, в ту саму секунду після named-start. За інших умов відновлення може затримуватися через повторні спроби резолвера або кешування помилки.
4. Serve-stale може завадити під час перенесення сервісу на нову IP-адресу. Якщо старий запис більше не дійсний, клієнти продовжать використовувати неправильну адресу довше за початковий TTL.

## Фінальний файл зони

```text
; Zone se-201-20.lab — starting version.
; After every change: increase the serial, then run zone-reload
$TTL 120
@     15 IN SOA ns.se-201-20.lab. admin.se-201-20.lab. (
            2026122104 ; serial
            3600       ; refresh
            600        ; retry
            86400      ; expire
            90         ; minimum
        )
@     IN NS ns.se-201-20.lab.
ns    IN A 10.53.1.1

; ---- add records from your variant card below this line ----
www IN A 10.53.0.81
files IN CNAME www
mail IN A 10.53.0.80
@ IN MX 40 mail
@ IN TXT "lab-token=86332828"
beta 25 IN A 10.53.0.81
new-eblbg IN A 10.53.0.80
```

## Висновки

**Що виявилося несподіваним.** Після зупинки авторитативного сервера resolver-b повернув TTL 30 с, хоча в зоні для beta встановлено 25 с. Це окремий TTL відповіді в режимі serve-stale. Resolver-a двічі завершив запит тайм-аутом.

**Яке питання залишилося без відповіді.** Чому перший запит після перезапуску resolver-a тривав 401 мс, хоча сумарна оцінка затримок трьох серверів становить близько 120 мс? Журнали підтвердили додаткові звернення до root, але для точного розподілу 401 мс між усіма обмінами потрібен окремий аналіз мережевого трафіку.

## Декларація використання ШІ

Використовувалися інструменти ШІ: так.

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що виконано самостійно |
|---|---|---|---|
| 1 | ChatGPT | Поясни, як працює DNS-кешування та що означає TTL у відповіді dig | Допомога з командами, поясненням результатів та оформленням звіту. Команди, налаштування стенда та вимірювання виконано студентом. |
