# Development

Java 17, JavaFX 21, Maven and JUnit 5.

```bash
mvn javafx:run   # start the program
mvn test         # run the unit tests
mvn package      # build the runnable jar
```

| Package | Content |
|---|---|
| `model` | classrooms, courses, data repository, schedule, settings |
| `io` | CSV import, data export, schedule export |
| `scheduler` | the scheduling engine |
| `validation` | independent check of a finished schedule |
| `ui` | windows, tabs, dialogs, help |

The Windows and macOS setup files are built on GitHub with **Actions > Release > Run workflow**. The workflow installs each file, starts the program and then publishes the release.

Bugs are tracked on the [Issues](https://github.com/SerkanAtakk/exam-scheduler/issues) page.
