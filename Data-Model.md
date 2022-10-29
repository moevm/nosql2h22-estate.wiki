# Описание нереляционной модели данных
## Графическое представление 
![](https://i.imgur.com/07I0GRB.png)

## Подробное описание
БД содержит одну коллекцию "Houses"
Коллекция "Houses":
- "Название поля" - Описание поля
- _id - Номер
- street - Улица
- houseNumber - Дом
- housing - Корпус
- character - Литера
- entrance - Парадная
- district - Район
- commune - Коммунальные
  - roomsCount - Количество комнат
  - count - Количество квартир с данным количеством комнат
- series - Серия, тип проекта
- yearBuild - Год постройки
- yearReconstruct - Год проведения реконструкции
- areaHouse - Общая площадь здания, м2
- areaLiving - Площадь жилых помещений, м2
- areaFunctional - Площадь нежилых помещений функционального назначения, м2
- countLadder - Число лестниц
- countFloor - Число этажей
- countLiving - Количество проживающих
- areaAttic - Площадь мансард, м2
- hasCentalHeating - Центральное отопление
- hasAutonomousBoiler - Автономная котельная
- hasFurnanceHeating - Печное отопление
- hasCentralHotWater - Центральное горячее водоснабжение
- hasCentalHotWaterGas - Горячее водоснабжение от газовых колонок
- hasCentralHotWaterWood - Горячее водоснабжение от дровяных колонок
- hasCentralElectricity - Центральное электроснабжение
- hasCentralGas - Центральное газоснабжение
- hasChute - Мусоропроводы
- flat - Квартиры
  - roomsCount - Количество комнат
  - count - Количество квартир с данным количеством комнат
- functionalCount - Количество встроенных нежилых помещений
- yearLiftBuild - Год ввода лифтов в эксплуатацию
- yearLiftReconstruct - Год реконструкции лифтов
- yearLiftUpgrade - Год модернизации лифтов
- areaCleaning - Общая площадь уборки придомовых территорий, м2
- tapDate - Дата составления ТЭП
- mcName - Полное наименование управляющей компании
- hasAccident - Аварийность
- capitalRepairDates - Год проведения капитального ремонта
- workTypes - Виды работ
- countChute - Количество стволов мусоропровода
- areaMetalRoof - Площадь металлической кровли
- countLift - Общее количество лифтов
- countIntercom - Количество ПЗУ
- areaBasement - Площадь подвалов, м2

## Оценка объема
Коллекция "Houses":

Название поля | Тип данных | Размер данных
--- | --- | ---
_id | ObjectId | 12 bytes
street | UTF-8 String | 4 * 64 = 256 bytes
houseNumber | Array[Int32] | 12 bytes в среднем (среднее кол-во 1)
housing | Int32 | 4 bytes
character | UTF-8 String | 4 * 32 = 128 bytes
entrance | Array[Int32] | 19 bytes в среднем (среднее кол-во 2)
district | UTF-8 String | 4 * 32 = 128 bytes
commune | Array[Object] | 75 bytes в среднем (среднее кол-во 2)
series | UTF-8 String | 4 * 16 = 64 bytes
yearBuild | Int32 | 4 bytes
yearReconstruct | Int32 | 4 bytes
areaHouse | Float | 4 bytes
areaLiving |  Float | 4 bytes
areaFunctional | Float | 4 bytes
countLadder | Int32 | 4 bytes
countFloor | Int32 | 4 bytes
countLiving | Int32 | 4 bytes
areaAttic | Float | 4 bytes
hasCentalHeating | Boolean | 1 bytes
hasAutonomousBoiler | Boolean | 1 bytes
hasFurnanceHeating | Boolean | 1 bytes
hasCentralHotWater | Boolean | 1 bytes
hasCentalHotWaterGas | Boolean | 1 bytes
hasCentralHotWaterWood | Boolean | 1 bytes
hasCentralElectricity | Boolean | 1 bytes
hasCentralGas | Boolean | 1 bytes
hasChute | Boolean | 1 bytes
flat | Array[Object] | 75 bytes в среднем (среднее кол-во 2)
nonCommuneRooms | Array[Int32] | 19 bytes в среднем (среднее кол-во 2)
functionalCount | Int32 | 4 bytes
yearLiftBuild | Int32 | 4 bytes
yearLiftReconstruct | Int32 | 4 bytes
yearLiftUpgrade | Int32 | 4 bytes
areaCleaning | Float | 4 bytes
tapDate | Date | 8 bytes
mcName | UTF-8 String | 4 * 64 = 256 bytes
hasAccident | Boolean | 1 bytes
capitalRepairDates | Array[Int32] | 26 bytes в среднем (среднее кол-во 3)
workTypes | Array[UTF-8 String[64]] | 782 bytes в среднем (среднее кол-во 3)
countChute | Int32 | 4 bytes
areaMetalRoof | Float | 4 bytes
countLift | Int32 | 4 bytes
countIntercom | Int32 | 4 bytes
areaBasement | Float | 4 bytes

Средний объем узла V = 1950 bytes

## Запросы
- Запрос на добавление узлов
```python
db.houses.insert_many([{
    "_id": id,
    "street": street,
    "houseNumber": houseNumber,
    "housing": housing,
    "character": character,
    "entrance": entrance,
    "district": district,
    "commune": commune,
    "series": series,
    "yearBuild": yearBuild,
    "yearReconstruct": yearReconstruct,
    "areaHouse": areaHouse,
    "areaLiving": areaLiving,
    "areaFunctional": areaFunctional,
    "countLadder": countLadder,
    "countFloor": countFloor,
    "countLiving": countLiving,
    "areaAttic": areaAttic,
    "hasCentalHeating": hasCentalHeating,
    "hasAutonomousBoiler": hasAutonomousBoiler,
    "hasFurnanceHeating": hasFurnanceHeating,
    "hasCentralHotWater": hasCentralHotWater,
    "hasCentalHotWaterGas": hasCentalHotWaterGas,
    "hasCentralHotWaterWood": hasCentralHotWaterWood,
    "hasCentralElectricity": hasCentralElectricity,
    "hasCentralGas": hasCentralGas,
    "hasChute": hasChute,
    "flat": flat,
    "nonCommuneRooms": nonCommuneRooms,
    "functionalCount": functionalCount,
    "yearLiftBuild": yearLiftBuild,
    "yearLiftReconstruct": yearLiftReconstruct,
    "yearLiftUpgrade": yearLiftUpgrade,
    "areaCleaning": areaCleaning,
    "tapDate": tapDate,
    "mcName": mcName,
    "hasAccident": hasAccident,
    "capitalRepairDates": capitalRepairDates,
    "workTypes": workTypes,
    "countChute": countChute,
    "areaMetalRoof": areaMetalRoof,
    "countLift": countLift,
    "countIntercom": countIntercom,
    "areaBasement": areaBasement
}])
```
- Запрос на обновление данных об доме (добавление информации о соседях-узлах)
```python
db.houses.update_one(
    {"_id": id}, 
    {
        "$set": {"hasAccident": True}
    }
)
```
- Запрос на обновление данных о доме по его id (добавление информации о реконструкции)
```python
db.houses.update_one({
    '_id': id,
    {
        "$set": {"yearReconstruct": 2022}
    }
})
```
- Запрос для поиска домов, построенных после 1990 года.
```python
db.houses.find({
    'yearBuild': {'$gt': yearBuild}
})
```
- Запрос для подсчета кол-ва аварийных домов с id не равным определенному, имеющих определенный год строения.
```python
db.houses.count_documents({
    '_id': {'$ne': id},
    'yearBuild': yearBuild,
    'hasAccident': True
})
```


# Аналогичная реляционная модель
## Графическое представление
![](https://i.imgur.com/fxsEl5n.png)
