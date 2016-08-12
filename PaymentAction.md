Запрос оплаты.


Пример запроса:
```
POST http://ws.demo.webservices.aero/ HTTP/1.1
Host: ws.demo.webservices.aero
Accept: */*
Connection: Keep-Alive
Content-Length: 502
Content-Type: application/x-www-form-urlencoded

{"jsonrpc":"2.0","id":1,"method":"PaymentAction","params":[
  {"Type":"Site","System":"Agent","Key":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX","UserIP":"127.0.0.1","UserUUID":""},
  {"ID":"2343-3843","Gate":"CreditCard"},
  {"Compress":"","Language":"RU"}
]}
```

Центральная часть запроса:
```
{
// Номер счета
"ID":"XXXX-XXXX",

// Способ оплаты
"Gate":"CreditCard"
}
```
В ответ вы получите ссылку для переадресации пользователя в платежный шлюз.

<br><br>
**Пример запроса оплаты «с депозита» (центральная часть запроса):**
```
{
// Номер счета
"ID":"XXXX-XXXX",

// Способ оплаты
"Gate":"Deposit",

// Уникальный код, сгенерированный на вашей стороне т.н. «соль», минимум — 20,
// максимум — 50 символов, только латинские буквы и цифры.
// Код должен быть уникальным для каждого запроса оплаты.
"Salt":"Suvl22lwQi49o3EoF4eC9UYcX37l37",

// Т.н. «подпись», формирующаяся по формуле:
// md5(ID:Gate:Salt:Password)
"Sign":"033bd94b1168d7e4f0d644c3c95e35bf"
}
```
В ответ получите подтверждение платежа или ошибку.

Пример ответа:
```
(object) BaseJsonRpcCall Object
(
    [Id] => 1
    [Method] => PaymentAction
    [Params] => Array
        (
            [0] => Array
                (
                   ...
                )

            [1] => Array
                (
                    [ID] => XXXX-XXXX
                    [Gate] => Deposit
                    [Salt] => Suvl22lwQi49o3EoF4eC9UYcX37l37
                    [Sign] => 033bd94b1168d7e4f0d644c3c95e35bf
                )

        )

    [Errors] => Array
        (
        )

    [Notifications] => Array
        (
        )

    [Result] => stdClass Object
        (
            [Time] => 2016-08-10T13:18:10+04:00
            [ID] => XXXX-XXXX
            [Gate] => Deposit
            [Data] => stdClass Object
                (
                    [Deposit_RUB] => 1 <-- Остаток депозита
                    [Credit_RUB] => 0.00 <--  Установленный Кредитный лимит
                    [PayBalanceBefore] => 9825.00 <-- Баланс Депозита до платежа
                    [PayBalanceAfter] => 1 <-- Баланс депозита после списания средств
                )

            [Status] => Paid <-- Обновленный статус счета
            [Debug] => Array
                (
                )

        )
)
```
