
## Design Choices ##
*	Use statics over Enums.  Enums are a natural fit for groups of static final
	constants, however, Enums do not allow generic types at the individual level.
	That is, all enums of an Enum type have the same class signature, and thus, 
	cannot be made to return different types from their getValue() method.


