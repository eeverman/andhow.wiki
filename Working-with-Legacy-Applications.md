AndHow provides easy configuration for new applications, but what about existing applications that rely on finding specifically named properties?

AndHow uses _alias_ and _exports_ to bridge the gap between legacy 'name dependent' applications and its name insensitive approach.  Here is an example PropertyGroup that might be used for a legacy application:
```java
@GroupExport(
	exporter=SysPropExporter.class,
	exportByCanonicalName=Exporter.EXPORT_CANONICAL_NAME.NEVER,
	exportByOutAliases=Exporter.EXPORT_OUT_ALIASES.ALWAYS
)
@GroupInfo(name="Shopping cart service configuration", desc="Config's communication to backend sis")
public interface ShoppingCart extends PropertyGroup {
	StrProp SERVICE_URL = StrProp.builder().mustEndWith("/").aliasInAndOut("cart.svs").build();
	IntProp TIMEOUT = IntProp.builder().defaultValue(20).aliasInAndOut("cart.to").build();
	StrProp QUERY_ENDPOINT = StrProp.builder().aliasInAndOut("cart.query").build();
	StrProp ITEM_ENDPOINT = StrProp.builder().required().aliasInAndOut("cart.item").build();
}
```