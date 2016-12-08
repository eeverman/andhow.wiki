NOTE:  This list is being ported over to the GitHub Issues.  Crossed out issues are actual completed work.  Otherwise they are issues that haven't been moved to the Issues list.

*	~~Validate default values to ensure bad defaults cannot be spec'ed~~
*	~~Need some additional basic validators~~
*	~~Need to print full error messages when the AppConfig is forced to stop~~
*	~~Need to print full sample files~~  Still need to add for CmdLineLoader
*	~~Validators should describe their criteria so it can be included in sample files~~
*	~~Need to add blocking on getting App instances that are not ready~~
*	Separate from forcedValues, the AppConfig should accept default values for
	cases where the app wants to create defaults if nothing is spec'ed.  This would
	be implemented by adding a FixedValueLoader at the end of the chain.
*	AppConfigDefinition might be better named AppConfigRuntimeDefinition, b/c it
	is not a full definition - only the needed def for runtime (ie. no Loader info).
*	.builder() should be a static method on ConfigPoint classes.
*	The SecurityProblem ConstructionProblem is untested, however, this may not be needed
	if the logic for finding child points is moved to a static method of ConfigPointGroup.
*	Need some additional basic ConfigPointTypes.
*	As a convenience, CP.getValue() should accept a default value.
*	Aliases should throw an error if they contain commas
*	Aliases should show a warning if they contain dots.  This could be used to
	match legacy names, so no warning if contained in a fixed name Group.
*	Eliminate the need for CommonsLang (very, very close to doing that).