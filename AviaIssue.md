Запрос выписки в обход системы контроля оплаты.

**Кастомный метод. Подключается дополнительно, тип авторизации обсуждается отдельно.  
По-умолчанию не доступен.**

Пример запроса:
```
POST http://ws.demo.webservices.aero/ HTTP/1.1
Host: ws.demo.webservices.aero
Accept: */*
Connection: Keep-Alive
Content-Length: 502
Content-Type: application/x-www-form-urlencoded

{"jsonrpc":"2.0","id":1,"method":"AviaIssue","params":[
	{"Type":"Site","System":"Agent","Key":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX","UserIP":"127.0.0.1","UserUUID":""},
	{"PNR":"AAABBB","Surname":"IVANOV"},
	{"Compress":"","Language":"RU","TimeLimit":120}
]}
```