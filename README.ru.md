# nginx-proxyrealip

`ngx_http_proxyrealip_module` подставляет в `$remote_addr` и `$remote_port` адрес и порт источника из PROXY protocol, если соединение пришло от доверенного прокси. Модуль нужен, например, когда перед nginx стоят HTTP-прокси и TCP-балансировщик. Балансировщик передаёт адрес HTTP-прокси через PROXY protocol, а HTTP-прокси передаёт адрес клиента в HTTP-заголовке. Каждый из этих адресов nginx проверяет отдельно.

## Пример конфигурации

В этом примере nginx принимает соединение от TCP-балансировщика `192.0.2.10`. Балансировщик указывает в PROXY protocol адрес HTTP-прокси `198.51.100.20`. Этот прокси сам устанавливает заголовок `X-Real-IP` с адресом клиента.

![Запрос проходит через CDN и TCP-балансировщик до nginx, где proxyrealip устанавливает адрес CDN, а realip восстанавливает адрес клиента.](doc/proxyrealip-flow.svg)

```nginx
http {
    server {
        listen 8080 proxy_protocol;

        # Принимаем адрес из PROXY protocol от TCP-балансировщика.
        set_proxyrealip_real_ip_from 192.0.2.10;

        # Принимаем X-Real-IP от HTTP-прокси.
        set_real_ip_from 198.51.100.20;
        real_ip_header X-Real-IP;
    }
}
```

Если HTTP-прокси передал `X-Real-IP: 203.0.113.42`, в журнал доступа можно записать и адрес клиента (`$remote_addr` равен `203.0.113.42`), и адрес TCP-балансировщика (`$proxyrealip_remote_addr` сохраняет значение `192.0.2.10`).

## Сборка nginx

**При сборке указывайте `nginx-proxyrealip` строго после `ngx_http_realip_module`, чтобы при обработке запроса `nginx-proxyrealip` срабатывал перед ним.** В фазах `POST_READ` и `PREACCESS` nginx вызывает обработчики в обратном порядке регистрации. Так штатный realip проверяет адрес HTTP-прокси, полученный на первом шаге. [Порядок вызова обработчиков в nginx](https://github.com/nginx/nginx/blob/master/src/http/ngx_http.c#L512-L519).

### Статический модуль

Из каталога распакованных исходников nginx выполните команды для статической сборки. Замените путь в `--add-module` на путь к каталогу этого репозитория, содержащему файл `config`.

```sh
./configure \
    --with-http_realip_module \
    --add-module=/path/to/nginx-proxyrealip
make
```

Готовый бинарный файл — `objs/nginx`. Итоговый порядок модулей можно проверить сразу после `./configure`:

```sh
grep -nE '&ngx_http_(realip|proxyrealip)_module,' objs/ngx_modules.c
```

Первой должна идти строка с `&ngx_http_realip_module`, второй — с `&ngx_http_proxyrealip_module`.

### Динамический модуль

Чтобы собрать модуль для установленного nginx, используйте исходники той же версии nginx и совместимые параметры сборки. Команда `nginx -V` покажет версию и параметры сборки, в том числе `--with-compat`, если он включён. В примере предполагается, что в установленный nginx уже встроен `ngx_http_realip_module`.

```sh
./configure \
    --with-http_realip_module \
    --add-dynamic-module=/path/to/nginx-proxyrealip
make modules
```

Скопируйте `objs/ngx_http_proxyrealip_module.so` в каталог модулей nginx. Добавьте следующую строку в начало `nginx.conf`, перед блоками `events` и `http`. Если каталог модулей отличается от стандартного, укажите свой путь. [Документация nginx по директиве load_module](https://nginx.org/ru/docs/ngx_core_module.html#load_module).

```nginx
load_module modules/ngx_http_proxyrealip_module.so;
```

nginx регистрирует этот динамический модуль после встроенного realip, поэтому обработчик proxyrealip выполняется первым. Проверьте командой `nginx -t`, что nginx загружает модуль и принимает конфигурацию.

## Директива `set_proxyrealip_real_ip_from`

```nginx
set_proxyrealip_real_ip_from адрес;
```

Задаёт доверенный источник PROXY protocol. Принимает один аргумент — IP-адрес, сеть в формате CIDR, имя хоста или `unix:` для всех соединений через Unix-сокеты. Имя хоста разрешается при чтении конфигурации. Для нескольких источников повторите директиву.

Директива доступна в блоках `http`, `server` и `location`. По умолчанию список доверенных источников пуст. Вложенный блок наследует список родителя, пока в нём не задана собственная директива. Для приёма PROXY protocol укажите параметр `proxy_protocol` в директиве `listen`.

## Переменные

- `$proxyrealip_remote_addr` хранит адрес узла, с которым nginx установил соединение, до подстановки адреса из PROXY protocol.
- `$proxyrealip_remote_port` хранит соответствующий порт узла в десятичном виде. Если порт неизвестен или равен нулю, значение переменной — пустая строка.

Если модуль пропустил подстановку, переменные возвращают текущие адрес и порт удалённой стороны соединения.
