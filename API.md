# Использывание API

<pre>{
    Method:"login",
    Parameters:{
    login:"akrex",
    password:"rwq142qwrke"
    }
}
</pre>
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
<pre>
{
    Method:"profile",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Parameters:{
        username:"akrex"
    }
}</pre>
<pre>{
"Status" : "OK",
"Result" : {
"Id" : "772ce1c9-d3cf-4270-8063-6b8a02e99bb8",
"Username" : "Akrex",
"FirstName" : "РђР»РµРєСЃРµР№",
"Surname" : "РљСЂСЋС‡РєРѕРІ",
"Phone" : "23123213123",
"AvatarUrl" : "http://localhost:34425/Uploads/avatars/772ce1c9-d3cf-4270-8063-6b8a02e99bb81.gif",
"Address" : "eqweqweq"
}
}
</pre>