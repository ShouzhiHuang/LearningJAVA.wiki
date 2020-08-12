## SpringBoot

1.Create stand-alone Spring applications

2.Embed Tomcat, Jetty or Undertow directly (no need to deploy WAR files)

3.Provide opinionated 'starter' dependencies to simplify your build configuration

4.Automatically configure Spring and 3rd party libraries whenever possible

5.Provide production-ready features such as metrics, health checks, and externalized configuration

6.Absolutely no code generation and no requirement for XML configuration

we can use the [Initializer](https://start.spring.io) to start the development.

## Maven

validate - validate the project is correct and all necessary information is available

compile - compile the source code of the project

test - test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed

package - take the compiled code and package it in its distributable format, such as a JAR.

verify - run any checks on results of integration tests to ensure quality criteria are met

install - install the package into the local repository, for use as a dependency in other projects locally

deploy - done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.

For more details about the Maven commands please visit [Maven](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#:~:text=Maven%20is%20based%20around%20the%20central%20concept%20of%20a%20build%20lifecycle.&text=There%20are%20three%20built%2Din,of%20your%20project's%20site%20documentation.).

## Mybatis

MyBatis is a first class persistence framework with support for custom SQL, stored procedures and advanced mappings. MyBatis eliminates almost all of the JDBC code and manual setting of parameters and retrieval of results. MyBatis can use simple XML or Annotations for configuration and map primitives, Map interfaces and Java POJOs (Plain Old Java Objects) to database records.
For more details please visit [MyBatis](https://mybatis.org/mybatis-3/getting-started.html).