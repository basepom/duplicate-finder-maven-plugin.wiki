## Simple options

These options control aspects of the plugin execution.

```xml
<configuration>
    <skip>false</skip>
    <quiet>false</quiet>
    <checkCompileClasspath>true</checkCompileClasspath>
    <checkRuntimeClasspath>true</checkRuntimeClasspath>
    <checkTestClasspath>true</checkTestClasspath>
    <failBuildInCaseOfDifferentContentConflict>false</failBuildInCaseOfDifferentContentConflict>
    <failBuildInCaseOfEqualContentConflict>false</failBuildInCaseOfEqualContentConflict>
    <failBuildInCaseOfConflict>false</failBuildInCaseOfConflict>
    <printEqualFiles>false</printEqualFiles>
    <useDefaultResourceIgnoreList>true</useDefaultResourceIgnoreList>
    <preferLocal>true</preferLocal>
</configuration>
```

### skip

Skips the plugin execution completely. No other option is evaluated.

Default: **false**

### quiet

Reduces the amount of output that the plugin generates. Only errors
and warnings are reported.

Default: **false**

### checkCompileClasspath

Run the duplicate checker on the **compile** classpath. This includes
all dependencies in the following maven scopes: `compile`, `provided`,
`system`.

Default: **true**

### checkRuntimeClasspath

Run the duplicate checker on the **runtime** classpath. This includes
all dependencies in the following maven scopes: `compile`, `runtime`.

Default: **true**

### checkTestClasspath

wRun the duplicate checker on the **test** classpath. This includes all
dependencies in any maven scopes.

Default: **true**

### failBuildInCaseOfDifferentContentConflict

Fail the build if any class or resource on the class path is duplicate
and their SHA256 hash is different.

Default: **false**

### failBuildInCaseOfEqualContentConflict

Fail the build if any class or resource on the class path is duplicate
and their SHA256 hash is equal. Setting this flag to **true** also
reports any equal file equivalent to `printEqualFile`.

Default: **false**

### failBuildInCaseOfConflict

Fail the build if any class or resource on the class path is duplicate
and their SHA256 hash is different.

Default: **false**

### printEqualFiles

Report files that exist multiple times on the classpath even if their
SHA256 hash is equal.

Default: **false**

### useDefaultResourceIgnoreList

Ignore set of resources on the classpath which tend to be duplicates
all the time. The following regular expressions are matched:

* `^META-INF/.*`
* `^OSGI-INF/.*`
* `^licenses/.*`
* `.*license(\.txt)?$`
* `.*notice(\.txt)?$`
* `.*readme(\.txt)?$`
* `.*third-party(\.txt)?$`
* `.*package\.html$`
* `.*overview\.html$`

Default: **true**

### preferLocal

Only relevant for multi-module builds. If set to **true**, the plugin
will prefer the local builds (`target/classes` and
`target/test-classes` folders) of other sub-modules in the current
build over matching artifacts from the local ore remote artifact
repository.

This is almost always the preferred setting because it ensures that
the latest (current) build of other submodules is checked. The only
real use case for setting this flag to false if building each
submodule separately (not using the multi-module build) and installing
the resulting artifacts into the local repository.

Default: **true**

