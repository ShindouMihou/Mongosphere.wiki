## 🦖 Annotations
Mongosphere has a total of three annotations that you can use inside constructors to guide the library into performing certain tasks like ignoring variables or so.

- @MongoItem
  - This is a rather straightforward annotation with one value: key, depending on where it is placed, it directs values returned from MongoDB onto the correct location. 
  - If placed on a variable, it will fetch the value of the key specified and fill the variable with the value.
  - If placed on a parameter, it tells Mongosphere to grab the value of the key and fill the parameter with the value.
  - This is also required on constructors that Mongosphere should use (since the Java compiler doesn't keep the names of the parameters).

- @MongoConstructor
  - This has the most basic uses among the three annotations and tells Mongosphere to use this constructor when creating an instance of the object.
  - You should only have one constructor with MongoConstructor annotation since it will only use the first one it will find.
  - If MongoConstructor annotation is used then Mongosphere will not continue to fill the variables but rather fill whatever the parameter wants, for example, if you were to have three variables: `varA, varB, varC` and your MongoConstructor only wants: `varA, varC` then varB will be ignored by Mongosphere to prevent variable overriding.

- @MongoIgnore
  - This can only be placed on variables.
  - This tells Mongosphere to ignore the variable.

An example of MongoItem & MongoConstructor is here where `someContent` is equal to `content` on the database:
```java
    @MongoItem(key = "content")
    private String someContent;

    @MongoConstructor
    public TestModel(@MongoItem(key = "id") String id, @MongoItem(key = "content") String someContent) {
        this.id = id;
        this.someContent = someContent;
    }
```