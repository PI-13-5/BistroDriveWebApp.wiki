## Описание
Данный метод предназначен для получения списка заказов _текущего_ пользователя.<br \>
В качестве параметра нужно передать **incomingOrders**, которое может иметь значения **true** или false.<br \>
**incomingOrders** - указывает какие заказы надо выводить (те которые поступили повару (**true**), или те которые он сделал сам (**false**))<br \>
### Формат запроса:
```
{
    Method:"orderlist",
    Token:Ваш_Токен,
    Parameters:{
        incomingOrders:True_или_False
    }
}
```
В ответ вы получите список заказов с краткой информацией о них.
### Пример запроса
```
{
    Method:"orderlist",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Parameters:{
        incomingOrders:"true"
    }
}
```
### Пример ответа
```
{
	"Status" : "OK",
	"Result" : [
		{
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
			}
		},
		{
		"Id_Order" : 4,
		"Deadline" : "/Date(1446353247000)/",
		"IngridientsBuyer" : "РџРѕРєСѓРїР°С‚РµР»СЊ",
		"Payment" : "РќР°Р»РёС‡РЅС‹Р№",
		"Comunication" : "РўРµР»РµС„РѕРЅ",
		"Delivery" : "РЎР°РјРѕРІС‹РІРѕР·",
		"Status" : "РќРѕРІС‹Р№",
		"Total" : 40.00,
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
			"FirstName" : "РђР»РµРєСЃРµР№",
			"Surname" : "asdasda",
			"Phone" : "911911",
			"Address" : "daleko daleko"
			}
		}
	]
}
```