## ⭐ Inserting and Updating Models with Mongosphere
If you don't have a model created yet or haven't read [Creating Models](https://github.com/ShindouMihou/Mongosphere/wiki/Creating-Models) then please have a read at it first since that page is important for understanding how this works.

Please also read the [Creating Mongosphere](https://github.com/ShindouMihou/Mongosphere/wiki/Creating-Mongosphere) page if you haven't since we are using the Mongosphere API to perform the tasks.

## 🖤 Task
Our task today is to insert the model we created earlier with [Creating Models](https://github.com/ShindouMihou/Mongosphere/wiki/Creating-Models) to MongoDB by using the `MongoBase` object from [Creating Mongosphere](https://github.com/ShindouMihou/Mongosphere/wiki/Creating-Mongosphere).

To speed up the explanation, think of:
- `base` as MongoBase (from the earlier pages).
- `testModel` as TestModel (from the earlier pages).

### Step 1. Create a MongoCollective
To create a MongoCollective, all you need is the name of the database and collection and MongoDB should automatically generate them:
```java
MongoCollective collective = base.fromDatabase("databaseName").fromCollection("collectionName");
```

### Step 2. Insert the Test Model.
After creating the MongoCollective, you can easily insert the test model through the following:
```java
// If you want Mongosphere to automatically replace the document if a document with the same ID variable matches.
collective.insertOrReplace(testModel, "id");

// If you want to insert the document even if it means duplicating.
collective.insert(testModel);
```

There are also methods to update specific fields or insert many objects like `updateField(Model, Unique Identifier, Value)` or `insertOrReplaceMany(List<Model>, String identifier)` which are pretty self-explanatory at this point.