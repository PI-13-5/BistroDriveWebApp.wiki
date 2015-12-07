Для поиска следует испльзывать обычный метод [offers](https://github.com/PI-13-5/BistroDriveWebApp/wiki/_offers-(%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BF%D1%80%D0%B5%D0%B4%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B9)) но с дополнителными параметрами:
* **Search** - фраза, которая будет искаться в названиях
* **City** - id города, (для получения списка городов смотри метод [getcitylist](https://github.com/PI-13-5/BistroDriveWebApp/wiki/_getcitylist-%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%B0-%D0%B3%D0%BE%D1%80%D0%BE%D0%B4%D0%BE%D0%B2))
* **Category** - id категории, (для получения списка категорий смотри метод [getcategorylist](https://github.com/PI-13-5/BistroDriveWebApp/wiki/_getcategorylist-(%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%B0-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D0%B9-%D0%B1%D0%BB%D1%8E%D0%B4)))
* **MinPrice** - минимальная цена, необходимо указывать в паре с MaxPrice
* **MaxPrice** - максимальная цена, необходимо указывать в паре с MinPrice

Каждый параметр не являеться обязательным, их можно указывать частично (исключение пара **MinPrice MaxPrice**)
### Пример запроса:
```
{
    Method:"offers",
    Token:"28afdb4a2adf47ac98e4fc0b9f0c47ab",
    Parameters:{
        Limit:"10",
        Page:"0",
        Search:"te",
        City:"2",
        Category:"4",
        MinPrice:"1",
        MaxPrice:"1000"
    }
}
```