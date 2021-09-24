## 🐉 Mongosphere Models
Mongosphere has a few rules for creating models that you can use to insert or fetch from the MongoDB server.
- If the model has a constructor, either make it compatible with Mongosphere or create another constructor dedicated to Mongosphere.
- A variable must either match the name of the field on the database or use the @MongoItem annotation to redirect the name.

If you haven't already, please read [Mongosphere Annotations](https://github.com/ShindouMihou/Mongosphere/wiki/Annotations) for a greater explanation of all the annotations that will be used here which are all fairly critical annotations that may be heavily used in your application (if you are to use Mongosphere).

Now, let us create a simple Test Model like in the usage, shall we?

### Specifications
The model we will have today is a very simple model that has two Strings: `id` and `content` with the `content` being called as `value` on the database with two constructors, one for our own usage and one for Mongosphere's usage.

How it looks on the database:
```json
{
  "id": "someID",
  "value": "This is actually the content"
}
```


### Step 1. Create the Model class
```java
public class TestModel {

  private String id;
  private String content;

}
```

### Step 1.5(?). Guide Mongosphere to the correct values.
This step is optional but if the model has a variable that has a differing name on the database then this is required.
```java
public class TestModel {

  private String id;
  @MongoItem(key = "value") // Our database has content as value according to specifications.
  private String content;

}
```

## The steps after here are purely optional if you don't have a constructor.

### Step 2(?). Create the constructors.
This is optional and you can have a model without any constructors and Mongosphere will still work but our specifications mentioned having two constructors which we will follow accordingly.
```java
public class TestModel {

  private String id;
  @MongoItem(key = "value") // Our database has content as value according to specifications.
  private String content;

  public TestModel(String content, long creation) {
    this.id = UUID.randomUUID().toString() + "-"+creation;
    this.content = content;
  }

  public TestModel(String id, String content) {
    this.id = id;
    this.content = content;
  }

}
```

### Step 3(?). Specify the constructor Mongosphere should use.
This step is optional but required if you have constructors like this example.
```java
public class TestModel {

  private String id;
  @MongoItem(key = "value") // Our database has content as value according to specifications.
  private String content;

  public TestModel(String content, long creation) {
    this.id = UUID.randomUUID().toString() + "-"+creation;
    this.content = content;
  }

  @MongoConstructor
  public TestModel(@MongoItem(key = "id") String id, @MongoItem(key = "value") String content) {
    this.id = id;
    this.content = content; // Remember content is called value on our database according to specifications.
  }

}
```

After that, everything is ready to go and you can use all the methods on `MongoBase` however you like to.
