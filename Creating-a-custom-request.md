Imagine that there is a new endpoint (ResourceBlame) which takes a resource id and returns a JsonObject with 2 fields: author's id and resource id.\
Now let's create a new class which implements the SpigetRequest interface. Also, we must implement the ```#getRequestMethod()``` method.\
If you had ever played around with [SpiGet Documentation](https://spiget.org/documentation/), you know that the url looks something along the lines of: `https://api.spiget.org/v2/xxx` \
The xxx part is exactly what the implemented method changes.
#### Example
I'm going with the assumption that the ResourceBlame endpoint would be in the `/resources/resourceid/blame` path
```java
import com.kolapsag.spiget.request.SpigetRequest;

public class ResourceBlameRequest implements SpigetRequest {

    private static final int ESSENTIALSX_ID = 9083; 
    
    @Override
    public String getRequestMethod() { return "/resources/" + ESSENTIALSX_ID + "/blame"; }

}
```
Of course the resource id doesn't have to be hardcoded, you could take it from the constructor or from whatever hellish place you wish.

### What about parameters?
The scheme is almost the same. The only difference would be **extending** the ParameterizedSpigetRequest, insted of implementing the raw one.\
Just don't forget to build the parameters at the end.
#### Example
```java
import com.kolapsag.spiget.request.ParameterizedSpigetRequest;

public class ResourceBlameRequest extends ParameterizedSpigetRequest {

    private static final int ESSENTIALSX_ID = 9083;

    @Override
    public String getRequestMethod() { return "/resources/" + ESSENTIALSX_ID + "/blame" + parameterHandler.buildParameters(); }

}
```
You could also enforce Unsafe or Type parameters by building parameters from their respective classes. The extended class gives you their instances.