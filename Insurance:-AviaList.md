Список доступных видов страховок к Авиа.

WS Шлюз: http://ws.demo.webservices.aero/services/insurance/

Пример запроса:
```
POST http://ws.demo.webservices.aero/services/insurance/ HTTP/1.1
Host: ws.demo.webservices.aero
Accept: */*
Connection: Keep-Alive
Content-Length: 168
Content-Type: application/x-www-form-urlencoded

{"jsonrpc":"2.0","id":1,"method":"AviaList","params":[{"Type":"Site","System":"Agent","Key":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX","UserIP":"127.0.0.1","UserUUID":""}]}
```

Запрос состоит исключительно из строки авторизации. Доп. параметры не отправляются.
