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
    Method:"dishlist",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Paramethers:{
        Username:"Akrex"
    }
}</pre>
<pre>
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
}</pre>
<pre>
{
    Method:"dishinfo",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Parameters:{
        Id_Dish:"16"
    }
}</pre>
<pre>
{
"Status" : "OK",
"Result" : {
"Id" : 16,
"Name" : "Р›Р°РїС€Р° Р±СЂР°С‚РёС€РєР°",
"Description" : "РћС‡РµРЅСЊ РІРєСѓСЃРЅР°СЏ Р»Р°РїС€Р°",
"Ingridients" : "РњРЅРѕРіРѕ Р»Р°РїС€Рё",
"Type" : "РџРµСЂРІРѕРµ Р±Р»СЋРґРѕ",
"Image" : "http://localhost:34425/Uploads/dish/3d9893a16e538eba3f52f5e3c791e8e6.jpeg",
"Price" : 21.00,
"PriceWithIngridients" : 40.00
}
}
</pre>
<pre>
{
    Method:"offers",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Parameters:{
        Limit:"1",
        Page:"2"
    }
}
</pre>
<pre>
{
"Status" : "OK",
"Result" : {
"Limit" : 1,
"CurrentPage" : 1,
"List" : [
{
"Id" : 16,
"Name" : "Р›Р°РїС€Р° Р±СЂР°С‚РёС€РєР°",
"Description" : "РћС‡РµРЅСЊ РІРєСѓСЃРЅР°СЏ Р»Р°РїС€Р°",
"Ingridients" : "РњРЅРѕРіРѕ Р»Р°РїС€Рё",
"Type" : "РџРµСЂРІРѕРµ Р±Р»СЋРґРѕ",
"Image" : "http://localhost:34425/Uploads/dish/3d9893a16e538eba3f52f5e3c791e8e6.jpeg",
"Price" : 21.00,
"PriceWithIngridients" : 40.00
}
]
}
}
</pre>
<pre>
{
    Method:"orderinfo",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Parameters:{
        Id_Order:"3"
    }
}</pre>
<pre>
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
</pre>
<pre>
{
    Method:"orderlist",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Parameters:{
        incomingOrders:"true"
    }
}</pre>
<pre>{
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
}</pre>