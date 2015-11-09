## Описание
Данный метод предназначен для получения подробной информации о заказе. <br \>
В качестве параметров передаёться **Id_Order** (номер заказа). <br \>
Если указанный заказ не будет связан с текущем пользователем, то в ответ будет возвращена ошибка! <br \>
### Формат запроса:
```
{
    Method:"orderinfo",
    Token:Ваш_Токен,
    Parameters:{
        Id_Order:Ид_заказа
    }
}
```
В ответ вы получите информацию о заказе.<br \>
### Пример запроса
```
{
    Method:"orderinfo",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Parameters:{
        Id_Order:"3"
    }
}
```
### Пример ответа
```
{
	"Status" : "OK",
	"Result" : {
		"Id_Order" : 3,
		"Deadline" : "/Date(1446352872000)/",
		"IngridientsBuyer" : "РџРѕРєСѓРїР°С‚РµР»СЊ",
		"Payment" : "Visa",
		"Comunication" : "Email",
		"Delivery" : "Р”РѕСЃС‚Р°РІРєР° РєСѓСЂСЊРµСЂРѕРј",
		"Status" : "Р’С‹РїРѕР»РЅРµРЅ",
		"Comment" : "rewrw",
		"Total" : 15.00,
		"FinishTime" : "/Date(1446387926000)/",
		"Cook" : {
			"Id" : "772ce1c9-d3cf-4270-8063-6b8a02e99bb8",
			"Username" : "Akrex",
			"FirstName" : "РђР»РµРєСЃРµР№",
			"Surname" : "РљСЂСЋС‡РєРѕРІ",
			"Phone" : "23123213123",
			"AvatarUrl" : "http://localhost:34425/Uploads/avatars/772ce1c9-d3cf-4270-8063-6b8a02e99bb81.gif",
			"Address" : "eqweqweq"
		},
		"Customer" : {
			"FirstName" : "РџРµС‚СЏ",
			"Surname" : "РџРµС‚РµС‚РєРµРІРёС‡",
			"Phone" : "911911",
			"Address" : "daleko daleko"
		},
		"OrderList" : [
			{
			"Id" : 16,
			"Name" : "Р›Р°РїС€Р° Р±СЂР°С‚РёС€РєР°",
			"Image" : "http://localhost:34425/Uploads/dish/3d9893a16e538eba3f52f5e3c791e8e6.jpeg",
			"Price" : 21.00,
			"PriceWithIngridients" : 40.00
			}
		]
	}
}
```