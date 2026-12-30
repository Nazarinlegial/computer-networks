# Домашня робота №3. HTTP, TLS та обмін даними між сервісами

**Ковальчук Назар, Bachelor SE, група 1**

Комп’ютерні мережі, 30 грудня 2026 року

Перевірки виконано в Alpine Linux. Для HTTPS використано example.com. Для запитів зі зміною даних та демонстрації cookie піднято локальний API. Код стенда наведено в додатку.

## 1. Заголовки відповіді HTTP

```console
$ curl -sSI --max-time 12 https://example.com
HTTP/2 200
date: Wed, 30 Dec 2026 16:04:36 GMT
content-type: text/html; charset=utf-8
server: cloudflare
last-modified: Thu, 24 Dec 2026 19:13:32 GMT
allow: GET, HEAD
accept-ranges: bytes
age: 2
cf-cache-status: HIT
alt-svc: h3=":443"; ma=86400
```

Параметр `-I` формує запит HEAD. У витягу з відповіді видно **HTTP/2** та статус **200 OK**. Запит оброблено успішно, тіло документа для HEAD не передається. Заголовка Location у відповіді немає, перенаправлення не відбулось. Заголовок Content-Type описує HTML у кодуванні UTF-8. Сервер також рекламує підтримку HTTP/3 через Alt-Svc, але цей запит виконано через HTTP/2.

## 2. Створення і читання нотатки

Надсилаю JSON у локальний обробник. Параметр `-d` змушує curl використати POST, а `-i` додає заголовки відповіді до виводу.

```console
$ curl -si -H 'Content-Type: application/json' -d '{"title":"Networks"}' http://127.0.0.1:8080/notes
HTTP/1.0 201 Created
Server: BaseHTTP/0.6 Python/3.14.11
Date: Wed, 30 Dec 2026 16:04:36 GMT
Content-Type: application/json
Content-Length: 30
Set-Cookie: lab_demo=demo-01; Path=/; HttpOnly; Secure; SameSite=Lax
Location: /notes/1

{"id": 1, "title": "Networks"}
```

Статус **201 Created** означає, що створено запис. Сервер присвоїв ідентифікатор 1 і вказав адресу ресурсу в заголовку Location. Перевіряю результат окремим GET.

```console
$ curl -si http://127.0.0.1:8080/notes/1
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.14.11
Date: Wed, 30 Dec 2026 16:04:36 GMT
Content-Type: application/json
Content-Length: 30
Set-Cookie: lab_demo=demo-01; Path=/; HttpOnly; Secure; SameSite=Lax

{"id": 1, "title": "Networks"}
```

Отримано **200 OK**, ідентифікатор і заголовок збігаються з відповіддю POST.

| Ознака | GET | POST |
| --- | --- | --- |
| Призначення | Прочитати представлення ресурсу | Передати дані для обробки, наприклад створити запис |
| Передавання даних | Адреса й параметри запиту, у прикладі ідентифікатор у шляху | JSON у тілі запиту з відповідним Content-Type |
| Повторення | Метод безпечний та ідемпотентний за семантикою | Загальної гарантії ідемпотентності немає, повтор може створити дублікат |
| Кешування | Типове за дотримання правил кешування | Потребує явних умов кешування, підтримка обмежена |

Докладніше про методи та умови кешування — у [RFC 9110, розділ 9.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3).

## 3. Сертифікат і параметри TLS

Команда перевіряє ім’я вузла і ланцюжок довіри. У звіт включено витяг без ключів та даних сесії.

```console
$ openssl s_client -connect example.com:443 -servername example.com -verify_hostname example.com -verify_return_error </dev/null
subject=CN=example.com
issuer=C=US, O=SSL Corporation, CN=Cloudflare TLS Issuing ECC CA 3
Verification: OK
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Protocol: TLSv1.3
Verify return code: 0 (ok)
```

* Сертифікат виданий для **example.com**. Видавець — **Cloudflare TLS Issuing ECC CA 3**, організація SSL Corporation, США.
* Узгоджено **TLS 1.3**, набір шифрів **TLS_AES_256_GCM_SHA384**. AES-256-GCM захищає конфіденційність та цілісність записів, SHA-384 використовується в механізмі формування ключів TLS 1.3.
* Код перевірки **0 (ok)** вказує на успішне проходження перевірок OpenSSL на момент запиту.

## 4. Cookie та захист сесії

```console
$ curl -sv http://127.0.0.1:8080/ -o /dev/null 2>&1 | grep -i 'set-cookie:'
< Set-Cookie: lab_demo=demo-01; Path=/; HttpOnly; Secure; SameSite=Lax
```

Стенд повернув навчальний ідентифікатор `lab_demo=demo-01` для шляху `/`. Це фіктивне значення. Перевірено саме отримання заголовка Set-Cookie, збереження і повторне надсилання браузером у цьому досліді не перевірялися.

| Атрибут | Для чого потрібен |
| --- | --- |
| HttpOnly | Закриває доступ із JavaScript через document.cookie. Це знижує ризик викрадення ідентифікатора через XSS, хоча шкідливий скрипт усе ще здатен виконувати запити в контексті сторінки. |
| Secure | Обмежує передавання cookie захищеним транспортом. Для реального сервісу необхідний HTTPS. Сам заголовок у відповіді локального HTTP-стенда не шифрує трафік. |
| SameSite=Lax | Обмежує передавання під час міжсайтових запитів, залишаючи можливість переходу на сайт за звичайним посиланням верхнього рівня. |

Для робочої сесії потрібні непередбачуваний ідентифікатор, обмежений термін дії та анулювання на сервері після виходу. Опис атрибутів наведено в [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie).

## 5. Вибір протоколів для двох сценаріїв

**Біржовий графік у браузері.** Обираю [WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) через WSS. Після підключення браузер надсилає список тикерів, а сервер передає зміни котирувань без повторного опитування. Зміну підписки можна надіслати тим самим каналом. Після обриву варто отримати знімок стану й відновити потік з останнього номера події. Для односпрямованого потоку без частих змін підписки достатньо SSE.

**Обмін між білінгом та обліком акцій.** Обираю [gRPC](https://grpc.io/docs/what-is-grpc/core-concepts/) поверх HTTP/2 з Protocol Buffers. Типізований контракт визначає запит із тикером, кількістю акцій та ідентифікатором біржової заявки і відповідь із підтвердженням резерву. Компактні повідомлення й паралельні виклики через спільне з’єднання зменшують накладні витрати. Для запитів задаю граничний час очікування. Перед повтором операції сервіс перевіряє унікальний ідентифікатор заявки, щоб уникнути подвійного резервування.

## Додаток. Локальний стенд

Зберегти як `lab.py` і виконати `python3 lab.py`. Навчальний сервер зберігає одну нотатку в пам’яті до зупинки процесу та доступний лише через 127.0.0.1.

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json
notes = {}
class Handler(BaseHTTPRequestHandler):
    def respond(self, code, note):
        body = json.dumps(note).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length",str(len(body)))
        self.send_header("Set-Cookie","lab_demo=demo-01; Path=/; HttpOnly; Secure; SameSite=Lax")
        if code == 201:
            self.send_header("Location","/notes/1")
        self.end_headers()
        self.wfile.write(body)
    def do_GET(self):
        if self.path=="/notes/1" and notes: self.respond(200,notes)
        else: self.respond(200,{"status":"ok"})
    def do_POST(self):
        data = json.loads(self.rfile.read(int(self.headers['Content-Length'])))
        notes.update(id=1,title=data['title'])
        self.respond(201,notes)
HTTPServer(('127.0.0.1',8080),Handler).serve_forever()
```
