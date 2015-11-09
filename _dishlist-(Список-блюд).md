## Описание
Данный метод предназначен для получения списка блюд указанного пользователя.<br \>
В качестве параметра можно передать **username** по которому будет выведенная информация.<br \>
Если **username** не указан, то будет выведенная информация по текущему пользователю.
### Формат запроса:
```
{
    Method:"dishlist",
    Token:Ваш_токен,
    Parameters:{
        username:Имя_Пользователя
    }
}
```
В ответ вы получите список блюд указанного пользователя.
### Пример запроса
```
{
    Method:"dishlist",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
	Parameters:{
		username:"akrex"
	}
}
```
### Пример ответа
```
{
	"Status" : "OK",
	"Result" : [
		{
			"Id" : 16,
			"Name" : "Р›Р°РїС€Р° Р±СЂР°С‚РёС€РєР°",
			"Description" : "РћС‡РµРЅСЊ РІРєСѓСЃРЅР°СЏ Р»Р°РїС€Р°",
			"Ingridients" : "РњРЅРѕРіРѕ Р»Р°РїС€Рё",
			"Type" : "РџРµСЂРІРѕРµ Р±Р»СЋРґРѕ",
			"Image" : "http://localhost:34425/Uploads/dish/3d9893a16e538eba3f52f5e3c791e8e6.jpeg",
			"Price" : 21.00,
			"PriceWithIngridients" : 40.00
		},
		{
			"Id" : 32,
			"Name" : "testtest1",
			"Description" : "testtesttesttest123",
			"Ingridients" : "ewtwetwetwe",
			"Type" : "Р—Р°РІС‚СЂР°РєРё",
			"Image" : "http://localhost:34425/Uploads/dish/89684377c1706840355555da2e8d9028.png",
			"Price" : 213.32,
			"PriceWithIngridients" : 3213123.00
		}
	]
}
```