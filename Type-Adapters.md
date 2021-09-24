## 🌮 Type Adapters
Type Adapters is a means for Mongosphere to be able to parse custom objects that it cannot cast or parse by itself, you can easily create one and register it with Mongosphere for it to be able to understand a type of Class and handle it on its own after.

## 🏴 Task
Our task today is to create a `TypeAdapter` that will allow Mongosphere to comprehend our custom class which can be seen below, then register the `TypeAdapter`.

Example Custom Class:
```java
public class ATypeMongoshpereCannotUnderstand {

  private long time;

  public ATypeMongosphereCannotUnderstand(long time) {
    this.time = time;
  }

}
```

### Step 1. Create and Register the TypeAdapter
Yes, there is only one step that you need because Java 1.8 supports Lambdas and Functional Interfaces otherwise you'd be creating anonymous classes.
```java
Mongosphere.addAdapter(ATypeMongoshpereCannotUnderstand.class, 
            document -> new ATypeMongoshpereCannotUnderstand(document.getLong("time"));
```