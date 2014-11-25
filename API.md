### Pistachio Client API
Using Pistachio Client is simple, just new a client instance and call the lookup or store functions. Here is an example:

```java
import com.yahoo.ads.pb.PistachiosClient;
PistachiosClient client = new PistachiosClient();
client.store(234, "xyz".getBytes());
byte[] clientValue = client.lookup(id);
```

Javadoc:

http://lyogavin.github.io/Pistachio/apidocs/