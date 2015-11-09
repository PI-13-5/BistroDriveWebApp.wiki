## Описание
Данный метод предназначен для выполнения входа в систему и получение token`а, который необходим для использывания других методов.<br \>
### Формат запроса:
```
{
    Method:"login",
    Parameters:{
		login:"ИМЯ_ПОЛЬЗОВАТЕЛЯ",
		password:"ПАРОЛЬ"
    }
}
```
В ответ вы получите информацию о пользователе и его токен.<br \>
_Далее вам необходимо сохранить ваш токен для дальнейшего пользования системой._
### Пример запроса
```
{
    Method:"login",
		Parameters:{
		login:"akrex",
		password:"rwq142qwrke"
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