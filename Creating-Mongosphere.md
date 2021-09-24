## 🔦 Creating Mongosphere
As Mongosphere is simply more of an extension towards MongoDB Driver Sync, you can create Mongosphere similarly, for example. There are two methods within `Mongosphere` that can allow you to create a `MongoBase` where most of the interactions happen:
- `Mongosphere.create(ConnectionString)`
  - This creates a `MongoBase` with the default settings: `retryWritesAndRead, Connection String`.
  - An example of this is: `Mongosphere.create(new ConnectionString("mongodb://user:password@ip:27017"));`.
- `Mongosphere.create(MongoClientSettings)`
  - This creates a `MongoBase` with your own specified settings, for example, if you want to add encryption or compression settings like zStd or similar then you can set it up using MongoClientSettings.

We highly recommend keeping a single `Mongobase` instance for your entire application.