NOTE:  This list is being ported over to the GitHub Issues.  Crossed out issues are actual completed work.  Otherwise they are issues that haven't been moved to the Issues list.

*	~~Validate default values to ensure bad defaults cannot be spec'ed~~
*	~~Need some additional basic validators~~
*	~~Need to print full error messages when the AppConfig is forced to stop~~
*	~~Need to print full sample files~~  Still need to add for CmdLineLoader
*	~~Validators should describe their criteria so it can be included in sample files~~
*	~~Need to add blocking on getting App instances that are not ready~~
*	Explicitly handle the case of ConfigPointGroups extending other ConfigPointGroups.
	This might be allows to build up and easily register nested groups of params,
	but if two Groups extend the same base group, the 2nd child will bomb during
	registration b/c the super points would attempt to register twice under different
	names.  Super group w/ multiple child groups == bad / not allowed.
	One place that might aggregate  (many super groups into a single subclass
	Group) would be a module that has several logical groups.  When exposing
	those groups to a larger app, it would be nice to roll those all into a single
	Uber-Group so the parent app only has one group to register for that module.
	In that case, the registration should register names based on the most
	super-classy Group.
*	Redirect AppConfig errors during tests to some place other than out.
*	Add Password string that doesn't spew its values to the log.
*	Need to define how multiple entries for the same point are handled, even
	from the same loader (ie two entries in a prop file).  Right now I think the
	first would win, but maybe that should just throw an error?  What about multi-
	entries on the cmd-line?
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