Поиск авиабилетов.

Пример запроса:
```
POST http://ws.demo.webservices.aero/ HTTP/1.1
Host: ws.demo.webservices.aero
Accept: */*
Connection: Keep-Alive
Content-Length: 502
Content-Type: application/x-www-form-urlencoded

{"jsonrpc":"2.0","id":1,"method":"AviaSearch","params":[{"Type":"Site","System":"Agent","Key":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX","UserIP":"127.0.0.1","UserUUID":""},{"Routes":[{"Departure":"MOW","Arrival":"LED","Date":"2013-03-15"},{"Departure":"LED","Arrival":"MOW","Date":"2013-03-20"}],"Logic":"Default","Class":"Econom","Travellers":{"ADT":1,"CHD":0,"INF":0}},{"Compress":"","Format":"Combined","Return":"ByTimelimit","Language":"RU","Currency":["RUB","USD","EUR"],"TimeLimit":120}]}
```

![AviaSearch](https://raw.githubusercontent.com/ED-Group/WebServices.aero-Sample/master/screens/AviaSearch.png "AviaSearch")


Центральная часть запроса:
```
{
    // Список маршрутов.
    // Repeat: 1-6
    "Routes":[
        {
            "Departure":"MOW",
            "Arrival":"LED",
            "Date":"2013-03-15",

            // **Дополнительные (не обязательные) параметры:**
            // Время вылета: с...по...
            // В данном примере «с... 09ч 30м утра, до... 23ч 20м вечера»
            "TimeFrom":"0930",
            "TimeTo":"2320",

            // Поиск соседнего аэропорта: Радиус из точки вылета/прилета. Значение в километрах
            "DepartureRadius":"300",
            "ArrivalRadius":"300",

            // Конкретизируем авиакомпании на данном участке
            "Airline":"SU,UT,U6",

            // Конкретизируем номера рейсов на данном участке
            "Flight":"62,59,1088,...",

            // Класс участка: Econom/Business/First
            "Class":"Econom"
        },
        {
            "Departure":"LED",
            "Arrival":"MOW",
            "Date":"2013-03-20"
            // ...
            // доп. параметры как в пред. сегменте
            // ...
        }
    ],

    // Логика запроса. Настраивается индивидуально. По-умолчанию: Default
    "Logic":"Default",

    // Класс: Econom/Business/First
    "Class":"Econom",

    // Кол-во пассажиров
    "Travellers":{
        "ADT":1,
        "CHD":0,
        "INF":0
    },

    // Кол-во пересадок: All — любое кол-во; NonStop — только прямые рейсы; 1, 2, 3...9 — максимальное кол-во пересадок
    "Stops":"All"
}
```