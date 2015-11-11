Запрос календаря цен (+/-3 дня).

Центральная часть запроса:
```
{
    // Список маршрутов.
    // Repeat: 1-6
    "Routes":[
        {
            "Departure":"MOW",
            "Arrival":"LED",
            "Date":"2013-03-15"
        },
        {
            "Departure":"LED",
            "Arrival":"MOW",
            "Date":"2013-03-20"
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
    }
}
```