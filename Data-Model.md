# 1. Графическое представление
## NoSQL
```json
{
	"_id": "ObjectId",
	"severity": "Int",
	"time": {
		"start": "Timestamp",
		"end": "Timestamp"
	},
	"start": {
		"lat": "Double",
		"lng": "Double"
	},
	"end" : {
		"lat": "Double",
		"lng": "Double"
	},
	"distance": "Double",
	"description": "String",
	"country": "String",
	"state": "String",
	"county": "String",
	"city": "String",
	"address": {
		"number": "Int",
		"street": "String",
		"side": "String",
	},
	"weather": {
		"temperature": "Double",
		"wind_chill": "Double",
		"humidity": "Int",
		"pressure": "Double",
		"visibility": "Double",
		"wind_direct": "String",
		"wind_speed": "Double",
		"precipation": "Double",
		"condition": "String"
	},
	"near_objects": {
		"amenity": "Boolean",
		"bump": "Boolean",
		"crossing": "Boolean",
		"give_way": "Boolean",
		"junction": "Boolean",
		"no_exit": "Boolean",
		"railway": "Boolean",
		"roundabout": "Boolean",
		"station": "Boolean",
		"stop": "Boolean",
		"traffic_calming": "Boolean",
		"traffic_signal": "Boolean",
		"turning_loop": "Boolean"
	},
	"day_period": "String"
}
```
## SQL
![sql_model](https://github.com/moevm/nosql2h20-accidents-usa/blob/master/data_model/sql_model.png)
# 2. Описание назначений коллекций, типов данных и сущностей
## NoSQL
Так как исходные данные представляют собой одну общую таблицу с описанием аварий - в базе данных будет создана одна коллекция - accidents. Каждая авария - это документ коллекции (описывает сущность Accident). При наличии всех данных один документ будет иметь структуру как в п.1. Accident - сущность аварии, содержащая следующие атрибуты:
* _id - уникальный идентификатор аварии (12B)
* severity - целое число от 1 до 4, серьезность аварии (4B)
* time - объект времени аварии (8+8=16B)
   * start - время начала аварии
   * end - время конца аварии
* start - место начала аварии (8+8=16B)
   * lat - широта в координатах GPS
   * lng - долгота в координатах GPS
* end  - место завершения аварии (8+8=16B)
   * lat - широта в координатах GPS
   * lng - долгота в координатах GPS
* distance - протяженность дороги, пострадавшей в рез-те ДТП (8B)
* description - описание аварии (4*200=800B)
* country - страна, где произошла авария (4*2=8B)
* state - штат (4*2=8B)
* county - округ (15*4=60B)
* city - город (20*4=80B)
* address - адрес ближайшего к аварии дома (4+40*4+4=168B)
   * number - номер дома
   * street - улица
   * side - сторона улицы
* weather - погода при которой произошла авария (8+8+4+8+8+(4*5)+8+8+(4*25)=172B)
   * temperature - температура воздуха (в фаренгейтах)
   * wind_chill - температура ветра (в фаренгейтах)
   * humidity - влажность (в процентах)
   * pressure - давление воздуха (в дюймах)
   * visibility - видимость дороги (в милях)
   * wind_direct - направление ветра
   * wind_speed - скорость ветра (миль в час)
   * precipation - количество осадков (в дюймах), если есть
   * condition - погодные условия (дождь/снег/туман/и т.д)
* near_objects - близлежащие объекты дорожной и городской инфраструктуры (2*13=26B)
   * amenity - места обслуживания (рестораны/библиотеки/колледжи/и т.д.)
   * bump - лежачий полицейский
   * crossing - пешеходный переход
   * give_way - знак "главная дорога"
   * junction - перекресток
   * no_exit - тупик
   * railway - ж/д пути
   * roundabout - круговая развязка
   * station - остановка транспорта
   * stop - знак "Движение без остановки запрещено"
   * traffic_calming - любое устройство для снижения скорости движения
   * traffic_signal - светофор
   * turning_loop - расширенный участок шоссе с непроходимым островом для поворота
* day_period - время дня (день/ночь) (4B)
## SQL
В SQL модели - также единственная сущность Accident, только без группировки по блокам. Поля такие же как для NoSQL модели.
# 3. Оценка удельного объема информации, хранимой в модели
## NoSQL
Известно, что в датасете 3.5 миллиона записей. Для того, чтобы высчитать полный объем памяти, необходимый для хранения данных, умножим примерный объем одной записи 1398 байт (1.4 кБ) на количество записей в датасете: 1 398 * 3 500 000 = 4.56 гБ
При увеличении количества записей рост занимаемой памяти линейный.
## SQL
Учитывая, что при использовании реляционной БД ничего существенно не изменится в модели, то размер будет таким же как в нереляционной.
# 4. Избыточность модели
## NoSQL
Модель не несет в себе избыточности, т.к. было использовано естественное представление первичных данных. Конечно, можно выделить в отдельные сущности погодные условия и близлежащие с аварией объекты инфраструктуры, но это как раз приведет к избыточности, т.к. количество данных увеличится. Объем занимаемой памяти можно только минимально сократить, выносом повторяющихся данных, например таких как: city, street и т.д. - в отдельные сущности, но это приведет к усложнению структуры и уменьшению скорости работы, т.к. понадобится больше запросов.
# 5. Запросы к модели, с помощью которых реализуются сценарии использования
## NoSQL
Добавление данных о новом ДТП:


db.accidents.insertOne({"_id": "A-1", "severity": 3, "time": { "start": "08.02.2016  5:46:00", "end": "08.02.2016  11:00:00"}, "start": {"lat": 39.865147, "lng": -84.058723}, "distance": 0.01, "description": "Right lane blocked due to accident on I-70 Eastbound at Exit 41 OH-235 State Route 4.", "country": "US", "state": "OH", "county": "Montgomery", "city": "Dayton", "address": {"street": "I-70 E", "side": "R"},
"weather": { "temperature": 36.9, "humidity": 91, "pressure": 29.68, "visibility": 10.0, "wind_direct": "Calm", "precipation": 0.02, "condition": "Light Rain"}, "near_objects": { "amenity": false, "bump": false, "crossing": false, "give_way": false, "junction": false, "no_exit": false, "railway": false, "roundabout": false, "station": false, "stop": false, "traffic_calming": false, "traffic_signal": false, "turning_loop": false} , "day_period": "Night"})