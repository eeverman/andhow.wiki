*	`Properties` are declared as `public static final` constants in interfaces.  Use them in code like this: `MY_INTEGER_PROPERTY.getValue()`, which would return an Integer.  This is very different than most other configuration strategies which require you to keep a _magic key_ string in your code which is used to fetch the configuration value from a hashmap.  AndHow doesn't do this.  Instead, just call `getValue()` on a property instance to retrieve its value.
*	Since there are no magic key strings to keep track of, you don't need to worry about property names - just name them as you would a `static final` constant (which they are) within an interface.  When reading properties from a configuration source like JNDI or property files, the names used are deterministic canonical names based on the fully qualified _path_ of the property.  If you don't like the canonical names or need to match legacy code, you can add _aliases_.  An example of how the default (non-aliased) naming works:
```
package edu.schoolhouse
public interface WhiteBoardConfig extends PropertyGroup {
    IntProp WIDTH = IntProp.builder().defaultValue(2000).build();
    IntProp HEIGHT = IntProp.builder().defaultValue(1000).build();
}
```
Setting one of those values in a properties file would look like this:
```
edu.schoolhouse.WhiteBoardConfig.WIDTH : 2400
```

Reading one of those values would look like this:
```Java
Integer w = WhiteBoardConfig.WIDTH.getValue();
```
*	A group of related properties is a `PropertyGroup`.  A PropertyGroup is declared as an interface and contains `public static final` `Properties`.  Members of an interface are `public static final` by default, so that saves some typing.
*	An application must have single, defined *entry point* where configuration is initiated.  AndHow enforces this by blowing up (throwing a RuntimeException) if it is initiated a second time.  This is a key feature called *failing fast*.  This situation is risky, since it means that the configuration is non-deterministic, perhaps based on the order of loading.
*	Configuration values are fixed (unchanging) after initiation.
*	AndHow is initiated via a builder, which defines what Loaders are used and in which order.  Property values are set on a first win basis.  Example:
```
public static void main(String[] args) {
	AndHow.builder()
		.loader(new SystemPropertyLoader())	//Look for props in System.properties
		.loader(new JndiLoader())		//Try to load from JNDI
		.group(WhiteBoardConfig.class)
		.group(SomeOtherConfig.class)
		.build();
}
```
In the example above, if a property value was found by both the SystemPropertyLoader and the JndiLoader, the value found by the SystemPropertyLoader would be used, since it is first.
## Minor design considerations
*	Frequently used classes, like Property type, use very short names.  Examples: `StrProp` and `LngProp`
*	Less commonly used classes that might have unclear meanings, use fully explicit names, like `EnviromentVariableLoader` and `PropertyFileOnFilesystemLoader`.
*	All property values are currently single value, however, opening this to multi-value configuration values is something that is planned.  This would make it possible to, for instance, configure an arbitrary length list of service endpoints that fail-over from one to the next.