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

### Contributing
All contributions are welcomed and greatly appreciated as the primary contributors work on this outside of day-to-day jobs. 

#### Pull Request (PR's) Guide Lines

1. __Unit Testing__ 
A lot of effort has gone into refactoring and getting this library into a state where it is thoroughly unit tested. This has really paid off and we want to maintain the same diligence with unit testing for as long as this library is maintained. All pull requests must have accompanying unit tests. PR's without unit tests will, most likely, be rejected. The unit testing framework of choice is [spock](https://code.google.com/p/spock/). There are lots of examples in the existing code base and the existing contributors are more than happy to help out with unit testing.

2. __Keeping PR's Manageable__
  * Before starting on a feature or a bug, if you see some cleanup opportunities upfront try to do them all and group these into one or more logical commits. This way the code reviewer can focus on reviewing functional changes.
  * Never mix class rename/move changes with changes to the class itself.
  * Break up your commits into chunks of work. Group logical changes together into one commit. This gives a history and context as to what the thought processes is or how you arrived at the final solution.
  * If you encounter significant cleanup required mid-way through your work try to isolate that as a separate commit. This is not to say ever single minute cleanup needs to be in its own commit, just the large chunks of cleanup.

3. __Suggested Git Workflow__

### CI and Deployment