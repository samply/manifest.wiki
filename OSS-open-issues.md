| Issue/Topic| Suggestion | Decision |
|---|---|---|
|Location License|<ul><li>One license per project</li></ul>|Use global license and place link in POM and README|
|GIT|<ul><li>Use GIT flow</li></ul>|YES|
|GIT history|<ul><li>Publish history according to medicalinformatics</li><li>When HD/MIG branch is used as base: Mergers must decide for every project how to handle history</li><li>Full history is used after publishing to Github</li></ul>|YES|
|Author GIT|<ul><li>Real author as commit owner</li></ul>|YES but do not change GIT history|
|Author Java|<ul><li>No author mentioned in class header</li></ul>|YES and remove old entries|
|Comments in Code|<ul><li>Class comments are obligatory (with minor exceptions e.g. DTOs)</li><li>Use JavaDoc comments where possible</li><li>Write comments whenever methods are not self-explanatory (e.g. not for getter/setter)</li><li>See also: https://google.github.io/styleguide/javaguide.html#s7-javadoc</li></ul>|YES try to use comments everywhere|
|Parent POM|<ul><li>All SAMPLY members check which plugins should be included [Plugins (POM)](https://github.com/samply/manifest/wiki/Parent-POM-(Plugins))</li><li>Java 8 as default</li><li>Do not include dependencies of libraries</li><li>Write versions of plugins as properties (IntelliJ-style)</li><li>Enforce to use only non-SNAPSHOT-versions in master & develop</li><li>Enforce checking Google code style when using Maven profile (for CI)</li><li>Do not include JUnit in Parent</li></ul>|YES, Java 8 as default, no library dependencies, no version properties, no SNAPSHOT in develop, enforing of Google Code style only for merged projects, no JUnit in Parent|
|All POM's|Ordering of element according to https://maven.apache.org/developers/conventions/code.html#pom-code-convention||
|Explicit Transitive Dependencies||YES|
|CI tool|Start with GitHub Actions|YES|

