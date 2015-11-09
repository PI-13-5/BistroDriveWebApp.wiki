## Описание
Данный метод предназначен для получения информации о пользователе.<br \>
В качестве параметра можно передать **username** по которому будет выведенная информация.<br \>
Если **username** не указан, то будет выведенная информация по текущему пользователю.
### Формат запроса:
```
{
    Method:"profile",
    Token:Ваш_токен,
    Parameters:{
        username:Имя_Пользователя
    }
}
```
В ответ вы получите информацию о пользователе.
### Пример запроса
```
{
    Method:"profile",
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
	"Result" : {
		"Id" : "772ce1c9-d3cf-4270-8063-6b8a02e99bb8",
		"Username" : "Akrex",
		"FirstName" : "Alex",
		"Surname" : "Kruchkov",
		"Phone" : "23123213123",
		"AvatarUrl" : "http://localhost:34425/Uploads/avatars/772ce1c9-d3cf-4270-8063-6b8a02e99bb81.gif",
		"Address" : "eqweqweq"
	}
}
```