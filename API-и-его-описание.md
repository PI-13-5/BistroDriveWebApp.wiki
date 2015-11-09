# API
Все API Доступно по след ссылке: [http://bistrodrive.azurewebsites.net/api](http://bistrodrive.azurewebsites.net/api)
<br \>
Для доступа к API необходимо отправлять post запрос, который содержит JSON.
В ответ каждому запросу вы получите ответ.<br \>
<br \>
Каждый запрос содежит обязательные поля:<br \>
**Method** - метод к которому вы далете запрос. [Список методов](https://github.com/PI-13-5/BistroDriveWebApp/wiki/%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-API-%D0%9C%D0%B5%D1%82%D0%BE%D0%B4%D0%BE%D0%B2)<br \>
**Token** - необхоим для авторизации пользователя. Для его получения используйте метод Login. Далее его надо передавать во все методы.<br \>
**Parameters** - допольнительные параметры, которые вы передаёте в функцию.<br \>
## Ответ
Ответ будет разный в зависимости от того, какой метод вы использывали, но они все будут иметь одинаковую основу:
**Status** - статус запроса ("ОК" - все прошло хорошо, "Warning" - значение не найдено, незначительные ошибки, "Error" - Критическая ошибка)<br \>
**Result** - Результат выполнения функции<br \>
**Error** - если была ошибка, то тут будет содержаться ее краткое описание<br \>
### Примеры
Запрос
<pre>{
    Method:"dishlist",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Parameters:{
        Username:"Akrex"
    }
}</pre>
Ответ
<pre>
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
</pre>