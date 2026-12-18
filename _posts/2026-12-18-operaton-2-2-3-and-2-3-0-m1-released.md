---
layout: post
author: The Operaton Team
---

## Operaton 2.2.3 Released, and 2.3.0-M1 Preview Available

Today we published two releases: **Operaton 2.2.3**, a maintenance release for the 2.2 line, and **Operaton 2.3.0-M1**, the first milestone of the upcoming 2.3 line.

### Operaton 2.2.3 — maintenance release

2.2.3 keeps the 2.2 line current with its platform dependencies:

- **Spring Boot 4.1.4** and **Spring Framework 7.0.12** for the Spring Boot starter and the Spring integration
- **Apache Tomcat 11.0.30** for the Tomcat distribution and **Quarkus 3.40.2.1 LTS** for the Quarkus extension
- Updated JDBC drivers (PostgreSQL 42.7.15, SQL Server 13.6.3), scripting engines (Groovy 5.1.4, Jython 2.7.5) and libraries such as MyBatis 3.5.20 and logback 1.6.10

There are **no database schema changes** and no REST API changes, so upgrading from any 2.2.x release is a drop-in replacement. We recommend all 2.2.x users update.

The Docker images (`operaton/operaton`, `operaton/tomcat`, `operaton/wildfly`) are tagged `2.2.3` and `latest`, and the Helm chart **1.2.3** deploys 2.2.3.

Release notes: <https://docs.operaton.org/docs/documentation/reference/release-notes/2_2/>

### Operaton 2.3.0-M1 — milestone preview

**Operaton 2.3.0-M1** is the first milestone of the 2.3 line. It is a preview build for early testing — **not intended for production**. Highlights:

#### 1. Null Safety: Half of the Engine Now Declares Nullability
Operaton 2.3 continues the [JSpecify](https://jspecify.dev/) work started in 2.2. The share of `operaton-engine` classes covered by `@NullMarked` has roughly doubled, from 27% to **50%** (about 1,070 of 2,150 classes), now including persistence entities and the Process Virtual Machine. IDEs and static analyzers such as NullAway can check these contracts while you code. The annotations do not change runtime behavior.

#### 2. WildFly 42
The WildFly distribution moves to **WildFly 42.0.1.Final**, with the subsystem configurations aligned to the stock WildFly 42 configurations.

#### 3. Servlet Process Applications Detected Again
Process applications extending `ServletProcessApplication` were silently ignored in servlet containers such as Tomcat. They are now detected and deployed again, just like `JakartaServletProcessApplication` subclasses.

#### 4. Database Schema Version 7.26
2.3 starts the database schema version **7.26**. In this milestone the change is version-only: the upgrade scripts (`<database>_engine_7.25_to_7.26.sql`) add an entry to the schema log, but no tables or columns change.

The full release notes are kept up to date as the 2.3 line progresses: <https://docs.operaton.org/docs/documentation/reference/release-notes/2_3/>

Prerelease: <https://github.com/operaton/operaton/releases/tag/v2.3.0-M1>

### Thank You, Maven Central

A big thank-you to the Maven Central team at Sonatype: when our growing release size ran into the new publishing limits, they responded quickly and unblocked our releases. Their support for community open-source projects keeps Maven Central working for all of us.

### Get Started Today!

You can find the full release notes and migration guides in our [documentation](https://docs.operaton.org/docs/documentation/reference/release-notes/).

*   **Download:** Get the latest binaries from our [Downloads page](https://operaton.org/download).
*   **Forum:** Have questions or feedback? Join the discussion on our [forum](https://forum.operaton.org).

Thank you to all contributors and community members who continue to help shape Operaton. Every bug report, pull request, and forum discussion makes a difference!

*The Operaton Team*
