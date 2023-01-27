# Todo Syncing Server

A Kotlin-based server for synchronizing to-do lists between different devices.

Team: Jiaoyang Xu, Linus Zhang, Mingzhou Yue, and Zhichen Ni (Team 111)

## Sub-project Details

1. [Requirements](Requirements)
2. [Analysis and Design](Analysis-and-Design)
3. [Implementation](Implementation)
4. [Testing](Testing)

## Usage
Before using this server, you must have Java 18 or higher version installed on your computer.

To use this server, download the compressed latest release and unzip it first, and then change the current directory to `bin` inside your decompressed files.

Then execute the following command to start the server, you may need to tackle permission issues in order to start an HTTP server.
```bash
$ PORT='80' HOST='IP ADDRESS OF YOUR SERVER' JWT_SECRET='YOUR JWT SECRET' ./todo-syncing-server
```
Be sure the JWT Secret is the same as that of the todo web service.

The following link opens the swagger page of the RESTful APIs this server offers.
```
http://<YOUR HOST>/swagger-ui
```

## Acknowledgement

This project uses the following third-party libraries

- [Exposed](https://github.com/JetBrains/Exposed)
- [Ktor](https://ktor.io/)
- [H2 Database](https://www.h2database.com/html/main.html)
- [Kotlin Serialization](https://github.com/Kotlin/kotlinx.serialization)
- [Ktor Swagger-UI](https://github.com/SMILEY4/ktor-swagger-ui)