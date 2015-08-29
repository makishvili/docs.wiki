### Сравнение с датой 
```
db.mycollection.find({
    "mydate" : {"$gte": ISODate("2013-10-01T00:00:00.000Z")}
})
```
### Преобразование даты в строку при агрегировании
```
db.collection.aggregate([
    { $group: {
        _id: { $dateToString: { format: "%Y-%m-%d %H:%M", date: "$CreationDate" } },
        count: { $sum: 1 }
    }},
    { $sort : { count: -1 }}
])
```
[$dateToString aggregation operator](http://docs.mongodb.org/manual/reference/operator/aggregation/dateToString/#exp._S_dateToString)