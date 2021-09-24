## ⭐ Updating Models with Mongosphere
If you don't have a model created yet or haven't read [Creating Models](https://github.com/ShindouMihou/Mongosphere/wiki/Creating-Models) then please have a read at it first since that page is important for understanding how this works.

Please also read the [Creating Mongosphere](https://github.com/ShindouMihou/Mongosphere/wiki/Creating-Mongosphere) page if you haven't since we are using the Mongosphere API to perform the tasks.

## 🖤 Task
Our task today is to fetch the model we created earlier with [Creating Models](https://github.com/ShindouMihou/Mongosphere/wiki/Creating-Models) to MongoDB by using the `MongoBase` object from [Creating Mongosphere](https://github.com/ShindouMihou/Mongosphere/wiki/Creating-Mongosphere).

To speed up the explanation, think of:
- `base` as MongoBase (from the earlier pages).
- `testModel` as TestModel (from the earlier pages).

The model will have the following values:
- ID: `someId`
- Value (content): `someContent`

### Step 1. Create a MongoCollective
To create a MongoCollective, all you need is the name of the database and collection and MongoDB should automatically generate them:
```java
MongoCollective collective = base.fromDatabase("databaseName").fromCollection("collectionName");
```

### Step 2. Fetch the model
After creating the MongoCollective, you can easily fetch the test model through the following:
```java
TestModel model = collective.findWhere(TestModel.class, "id", "someID");
```