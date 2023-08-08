# Software Requirements
* [Python 3.x](https://www.python.org/downloads/)
* [Visual Studio Code](https://code.visualstudio.com/)
* [Git](https://git-scm.com/)
* [Postman](https://www.postman.com/)

# Install robotframework
```
$pip install robotframework
$pip install robotframework-seleniumlibrary
```
ตรวจสอบการติดตั้งด้วยคำสั่ง
```
$robot

แสดงผลดังนี้
[ ERROR ] Expected at least 1 argument, got 0.
Try --help for usage information.
```

### Install [newman](https://www.npmjs.com/package/newman) (postman cli)
* [NodeJS 18](https://nodejs.org/en/)

install newman
```
$npm install -g newman
```
ตรวจสอบการติดตั้ง
```
$newman
Usage: newman [options] [command]

Options:
  -v, --version               output the version number
  -h, --help                  display help for command

Commands:
  run [options] <collection>  Initiate a Postman Collection run from a given URL or
                              path

To get available options for a command:
  newman <command> -h
```


## Optional

### Continuous Integration Server
* [Jenkins](http://mirrors.jenkins.io/war-stable/latest/jenkins.war)
* [JDK 11](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html)

### Continuous Testing
* [Selenium Grid](https://www.seleniumhq.org/docs/07_selenium_grid.jsp)
* [Pabot](https://github.com/mkorpela/pabot)

### Create your library
* [Random email](Random-email)
* [Share Keywords With Resource Files](Share-Keywords-With-Resource-Files)
* [Share Keywords With Custom Libraries](Share-Keywords-WithCustom-Libraries)
* [Working with Data Driver library](Working-with-Data-Driver-library)


