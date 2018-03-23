Conflict resolution is pretty easy to do manually, with something like this:
```smalltalk
	onConflict: [ :ex | 
		ex existingProjectRegistration projectName = 'Magritte3' ifTrue: [
			ex newProjectRegistration baselineProjectSpec "The version we want is the one loaded via baseline, not the one via Configuration"
				ifNil: [ ex disallow ] 
				ifNotNil: [ ex allow ] ] ];
```

However, in CI, where you don't have total control over the script, you need another way. Here is a possible workaround that seems to mirror the manual solution above:
```smalltalk
BaselineOfMyCoolProject class>>#initialize
	Metacello new
		baseline: 'Magritte3';
		lock
```

There is an ongoing discussion in [Issue #333](https://github.com/hpi-swa/smalltalkCI/issues/333)

## Personal CI Builds Failing Pending Answer
* FU - `MetacelloConflictingProjectError` re LL
* SD - `Could not resolve: Magritte-Model [Magritte-Model] in /root/smalltalkCI-master/_builds/2018_03_23_00_21_24/pharo-local/package-cache`