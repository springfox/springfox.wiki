### Contributing
All contributions are welcomed and greatly appreciated as the primary contributors work on this outside of day-to-day jobs. Please look over the [contribution guidelines](https://github.com/martypitt/swagger-springmvc/wiki/Contribution-guidelines) before starting to work on an issue

### Development Environment
- idea intellij 13+
- Oracle java 1.6
- Apache Maven 3+ 

### Building (Maven)
Running tests with coverage:
```bash
mvn test jacoco:check //Report directory: \target\site\jacoco-ut
```

Coverage only
```bash
mvn jacoco:check
```

Deploy to local maven
```bash
mvn deploy
```

Coverage Help
```bash
mvn org.jacoco:jacoco-maven-plugin:0.6.3.201306030806:check
```

Skipping coverage
```bash
mvn deploy -Djacoco.skip=true
```

Pre Commit or before submitting a pull request
```bash
mvn verify
```

### CI and Deployment