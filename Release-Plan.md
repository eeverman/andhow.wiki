# Major Project Milestones
## 0.4.0 - Current Release
## 0.4.1 - Planned for November 2018
_**Focus:  Small fixes, cleanup and improved testing.**_  Some added features if there is time.
This release should be a completely compatible with the 0.4.0 release, which includes targetting JDK8  for the binaries.
## 0.5.0 - Unscheduled
_**Focus:  API changes and improvements.**_
There have been some places where early API decisions need to change, but that cannot be done without breaking users code.  This release will allow AndHow to change its API and users can upgrade when they are ready.
## 0.6.0 - Unscheduled
_**Focus:  Switch to JDK9 for binaries**_
Major switch to JDK9 build and JDK9 compatible jar.  After the switch to JDK9, it may not be possible to create a JDK8 compatible jar without maintaining a separate branch.  If that is the case, it may just be easiest to drop JDK8 unless a lot of users object.  JDK8 users could continue to use the 0.5.0 release.
## Notes and Assumptions
The current JDK8 build is forwards compatible for JDK9 and beyond.  This has been manually tested, but there is no CI that insures this.
Currently it does not look like it is possible to easily create a build that is JDK 8 and JDK 9 compatible.  If it is possible to do that, possibly with by using multiple Maven pom files, then the 0.5.0 release could be API changes and the switch to JDK 9.  ([There is a task to investigate this](https://github.com/eeverman/andhow/issues/470))

It would also be good to push the andhow_samples project to better represent real-world usage and have automation that builds the samples on all current JDKs (8-11) and platforms ('nix and Windows).  There is [a task for this](https://github.com/eeverman/andhow-samples/issues/5) as well.