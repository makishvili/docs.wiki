Отличная статья на хабре [Шпаргалка по mongodb: e-commerce, миграция, часто применяемые операции и немного о транзакциях](http://habrahabr.ru/post/259219/)
[Шпаргалки по MongoDB](http://habrahabr.ru/post/161985/)

### Коммандная строка:

Запуска mongodb shell
```bash
./mongo
```

Просмотр баз:
```
show dbs 
use db_name
show collections
```

### Сравнение с датой 
```
db.mycollection.find({
    "mydate" : {"$gte": ISODate("2013-10-01T00:00:00.000Z")}
})
```
### Преобразование даты в строку при агрегировании
[$dateToString aggregation operator](http://docs.mongodb.org/manual/reference/operator/aggregation/dateToString/#exp._S_dateToString)
```
db.collection.aggregate([
    { $group: {
        _id: { $dateToString: { format: "%Y-%m-%d %H:%M", date: "$CreationDate" } },
        count: { $sum: 1 }
    }},
    { $sort : { count: -1 }}
])
```

### Distincn и количество

```
db.log.distinct("device.id")
db.log.distinct("device.id").length
```