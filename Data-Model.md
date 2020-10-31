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
	"day_period": {
		"sunrise_sunset": "String",
		"civil_twilight": "String",
		"nautical_twilight": "String",
		"astronomical_twilight": "String"
	}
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
* county - округ
* city - город
* address - адрес ближайшего к аварии дома
   * number - номер дома
   * street - улица
   * side - сторона улицы
* weather - погода при которой произошла авария
   * temperature - температура воздуха (в фаренгейтах)
   * wind_chill - температура ветра (в фаренгейтах)
   * humidity - влажность (в процентах)
   * pressure - давление воздуха (в дюймах)
   * visibility - видимость дороги (в милях)
   * wind_direct - направление ветра
   * wind_speed - скорость ветра (миль в час)
   * precipation - количество осадков (в дюймах), если есть
   * condition - погодные условия (дождь/снег/туман/и т.д)
* near_objects - близлежащие объекты дорожной и иной инфраструктуры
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
* day_period - время дня (день/ночь)
   * sunrise_sunset - в зависимости от рассвета/заката
   * civil_twilight - на основе гражданских сумерек
   * nautical_twilight - на основе морских сумерек
   * astronomical_twilight - на основе астрономических сумерек
## SQL
В SQL модели - также единственная сущность Accident, только без группировки по блокам.
## 3. Оценка удельного объема информации, хранимой в модели
