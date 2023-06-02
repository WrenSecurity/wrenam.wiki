# Wren:AM Development Documentation

This wiki serves as a knowledge-base for development related topics.
The official project documentation can be found at https://docs.wrensecurity.org/wrenam/latest/index.html.


## Releasing Wren:AM

Make sure you are using Java 17 for the release.
Otherwise the release process is a standard Maven based release:

```shell
mvn release:prepare
mvn release:perform
```
