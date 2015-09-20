```
$ git clone https://github.com/movax10/sublator
$ cd sublator
```

Running with jetty maven plugin:

```
$ mvn clean package
$ mvn jetty:run
then go to http://localhost:8080/sublator
```

Running with installed tomcat:

```
$ mvn clean package -Popenshift
$ cp target/ROOT.war /path/to/tomcat
then go to http://localhost:8080/
```