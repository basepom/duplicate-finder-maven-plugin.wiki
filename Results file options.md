The duplicate finder plugin can write its results to a file to allow other tools to pick up and post-process them.

```xml
<configuration>
    <useResultFile>true</useResultFile>
    <resultFile>${project.build.directory}/duplicate-finder-result.xml</resultFile>
    <resultFileMinClasspathCount>2</resultFileMinClasspathCount>
</configuration>
```

There are a number of flags controlling the generation of the result file.

### `useResultFile`

Controls whether a result file is written nor not. By default a result file is written.

Default: **true**

### `resultFile`

The location of the result file. If the file already exists, it is overwritten. If the folder it should be created in does not exist, it is created.

By default, a file inside the `${project.build.directory}` (usually `target`) is created.

Default: **`${project.build.directory}/duplicate-finder-result.xml`**

### `resultFileMinClasspathCount`

As the result file contains a list of all classpath elements (see below), it will become very large for bigger projects with many classes and resources on the classpath. The `resultFileMinClasspathCount` element controls the minimum number of occurences of a class or resource on the classpath before it will be listed in the result file. Set this element to `1` to generate a complete list.

Default: **2**


## Result file format reference

The result file is in XML format. This reference describes version **`1`** of the result file format.

Any reader of a result file **MUST** expect and be able to deal with the documented elements and attributes. A reader **MUST** ignore any element and attribute that it encounters and that is not documented here.

The result file version will increment when there is a backwards incompatible change (e.g. a mandatory field gets removed or a new mandatory field gets added). Backwards compatible changes (e.g. adding a new attribute or element that is optional or removing an attribute that is optional) will not change the version number of the file.

### `duplicate-finder-result`

This is the root element.

| Attribute name | Function | Always present |
| -------------- | -------- | -------------- |
| `version`      | result file format, currently `1` | yes |

| Child element name | Function |
| ------------------ | -------- |
| `project`          | Information about the current project |
| `configuration`    | Plugin configuration information |
| `results`          | Plugin execution results |

### `duplicate-finder-result.project`

This element contains basic information about the project.

| Attribute name | Function | Always present |
| -------------- | -------- | -------------- |
| `artifactId`   | artifact id from the POM | yes |
| `groupId`      | group id from the POM | yes |
| `version`      | version from the POM | yes |
| `classifier`   | classifier from the POM | yes |
| `type`         | type from the POM | yes |

### `duplicate-finder-result.configuration`

Contains the plugin configuration as attributes. All available configuration options are present as attributes. All attributes are always present.

| Attribute name | Type | Notes |
| -------------- | -----| ----- |
| `skip` | boolean | always `false` |
| `quiet` | boolean | |
| `checkCompileClasspath` | boolean | |
| `checkRuntimeClasspath` | boolean | |
| `checkTestClasspath` | boolean | |
| `failBuildInCaseOfDifferentContentConflict` | boolean | |
| `failBuildInCaseOfEqualContentConflict` | boolean | |
| `failBuildInCaseOfConflict` | boolean | |
| `printEqualFiles` | boolean | |
| `preferLocal` | boolean | |
| `useDefaultResourceIgnoreList` | boolean | |
| `useResultFile` | boolean | Always `true` |
| `resultFileMinClasspathCount` | integer | |
| `resultFile` | string | |

| Child element name | Function |
| ------------------ | -------- |
| `ignoredResourcePatterns` | `ignoredResourcePattern` elements from configuration |
| `ignoredDependencies` | `ignoredDependencies` elements from configuration |
| `conflictingDependencies` | `conflictingDependencies` elements from configuration |

### `duplicate-finder-result.configuration.ignoredResourcePatterns`

This element may be empty if no `ignoredResourcePattern` elements are configured. If the deprecated `ignoredResources` element is used in the configuration, they are also listed here as `ignoredResourcePattern` elements.

| Child element name | Function |
| ------------------ | -------- |
| `ignoredResourcePattern` | A `ignoredResourcePattern` element from the configuration |

### `duplicate-finder-result.configuration.ignoredResourcePatterns.ignoredResourcePattern`

Contains a configured `ignoredResourcePattern` element. Each element is a string as configured in the plugin configuration. 

### `duplicate-finder-result.configuration.ignoredDependencies`

| Child element name | Function |
| ------------------ | -------- |
| `dependency` | A `dependency` element from the configuration |

### `duplicate-finder-result.configuration.ignoredDependencies.dependency`

Describes a dependency.

| Attribute name | Function | Always present |
| -------------- | -------- | -------------- |
| `artifactId`   | artifact id for the dependency | yes |
| `groupId`      | group id for the dependency | yes |
| `version`      | version for the dependency | no |
| `versionRange`      | version for the dependency | no |
| `classifier`   | classifier for the dependency | no |
| `type`         | type for the dependency | yes |


### `duplicate-finder-result.configuration.conflictingDependencies`

Contains a list of `conflictingDependency` elements. 

| Child element name | Function |
| ------------------ | -------- |
| `conflictingDependency` | A `conflictingDependency` element from the configuration |

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency`

Reflects a configured conflicting dependency.

| Attribute name | Type | Notes |
| -------------- | -----| ----- |
| `currentProject` | boolean | This is the value of the `currentProject` element from a `conflictingDependency` element in the configuration |
| `currentProjectIncluded` | boolean | Reflects whether the current project is present in this conflicting dependencies list. As it can be present by either setting the `currentProject` flag or including a matching dependency, this flag is different from the `currentProject` flag. |
| `wildcard` | boolean | `true` if this is a wildcard match (no classes, packages, resources or resourcePattern elements defined. |

| Child element name | Function |
| ------------------ | -------- |
| `dependencies` | Lists all the dependencies involved in this `conflictingDependency` section. |
| `packages` | Contains all defined package names from the plugin configuration. |
| `classes` | Contains all defined class names from the plugin configuration. |
| `resources` | Contains all defined resource names from the plugin configuration. |
| `resourcePatterns` | Contains all defined resource patterns from the plugin configuration. |

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.dependencies`

| Child element name | Function |
| ------------------ | -------- |
| `dependency` | A `dependency` element participating in this `conflictingDependency` |

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.dependencies.dependency`

Describes a dependency.

| Attribute name | Function | Always present |
| -------------- | -------- | -------------- |
| `artifactId`   | artifact id for the dependency | yes |
| `groupId`      | group id for the dependency | yes |
| `version`      | version for the dependency | no |
| `versionRange`      | version for the dependency | no |
| `classifier`   | classifier for the dependency | no |
| `type`         | type for the dependency | yes |

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.packages`

| Child element name | Function |
| ------------------ | -------- |
| `package` | `package` element from the configuration |

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.packages.package`

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.classes`

| Child element name | Function |
| ------------------ | -------- |
| `class` | `class` element from the configuration |

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.classes.class`

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.resources`

| Child element name | Function |
| ------------------ | -------- |
| `resource` | `resource` element from the configuration |

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.resources.resource`

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.resourcePatterns`

| Child element name | Function |
| ------------------ | -------- |
| `resourcePattern` | `resourcePattern` element from the configuration |

### `duplicate-finder-result.configuration.conflictingDependencies.conflictingDependency.resourcePatterns.resourcePattern`

### `duplicate-finder-result.results`

### `duplicate-finder-result.results.result`

### `duplicate-finder-result.results.result.conflicts`

### `duplicate-finder-result.results.result.conflicts.conflict`

### `duplicate-finder-result.results.result.conflicts.conflict.conflictResults`

### `duplicate-finder-result.results.result.conflicts.conflict.conflictResults.conflictResult`

### `duplicate-finder-result.results.result.conflicts.conflict.conflictResults.conflictResult.conflictNames`

### `duplicate-finder-result.results.result.conflicts.conflict.conflictResults.conflictResult.conflictNames.artifact`

### `duplicate-finder-result.results.result.ignoredResourcePatterns`

### `duplicate-finder-result.results.result.ignoredResourcePatterns.ignoreResourcePattern`

### `duplicate-finder-result.results.result.ignoredDirectoryPatterns`

### `duplicate-finder-result.results.result.ignoredDirectoryPatterns.ignoredDirectoryPattern`

### `duplicate-finder-result.results.result.classpathElements`

### `duplicate-finder-result.results.result.classpathElements.classpathElement`

