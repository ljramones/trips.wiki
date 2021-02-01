## Contributing

TRIPS is written in Java 15. If you don't have a Java programming environment installed, and/or if you've never written code in Java, it might be better for you to assist with [creating and updating documentation](https://github.com/ljramones/trips/wiki/Documentation-Process).  

If you want to write java code for this project, please reach out to me at ljramones at protonmail.com. Participation is welcome and I follow an informal scrum process. We work in 1 week sprints and I try to do 12 issues a sprint. All this is done in my spare time. We follow a gitflow branching strategy.

I, personally, am not a UI guy and my experience with JavaFX is entirely through the development of this application. What I am good at is the stuff behind the UI. If you are an experienced JavaFX person, I would be keen for the help, so long as its not a rewrite the whole thing. :)

More hands are better.

The pace of development is quite fast and we've dealt with 200 issues in the last 6 months since the project has arrived on GitHub.

### Resources used by the program
* Trips uses the H2 database internally, http://h2database.com/html/main.html H2 is a SQL database entirely written in Java
* TRIPS uses Spring Boot 2.4.2 as the overall framework: https://spring.io/projects/spring-boot
* TRIPS uses JavaFX 14 as the graphical front end: https://gluonhq.com/products/javafx/

The required resources are included in the repository if you clone it. 

### How to Contribute
1. Fork it!
2. Create your feature branch: `git checkout -b my-new-feature`
3. Commit your changes: `git commit -am 'Add some feature'`
4. Push to the branch: `git push origin my-new-feature`
5. Submit a pull request

Please read the [CONTRIBUTING.md](CONTRIBUTING.md) file for more details on how
to contribute to this project.

## Versioning

This project uses [SemVer](http://semver.org/) for versioning. For the versions
available, see the [tags on this repository](https://github.com/ljramones/trips/tags).

## Gitflow
This project is setup to work as a gitflow project. Please read [this guide on how gitflow works](https://nvie.com/posts/a-successful-git-branching-model/).

If you need a tool to make using gitflow easy to use, [check this one out as I use it](https://danielkummer.github.io/git-flow-cheatsheet/).

## Building
This project is configured as a spring boot application with a single jar to run.
The tripsapplication subpackage holds all the code need to generate a trip-_version_.jar, where _version_ is the releaseable version.

To build, simply run `mvn package`, which will put a compiled jar in the target subdirectory.
To run simply form the command line, `java -jar target/trips-version.jar`
