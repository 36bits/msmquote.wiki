# Overview
* The intention is to release a major or minor update to **msmquote** every quarter, in the month after the release of the quarterly [OpenJDK 21 update](https://wiki.openjdk.org/display/JDKUpdates/JDK+21u).
* Patch updates will be released as needed outside of the major/minor release schedule.

# Timetable
msmquote version|Release month
-|-
4.4.0|Feb 2024
4.5.0|May 2024

# Proposed Updates
msmquote version|Category|Description
-|-|-
4.4.0|Bug fix|Symbol sizes greater than the Money maximum will now be truncated instead of rejected when using the Yahoo Finance user-generated quote source.
4.4.0|Maintenance|Update to Java 21.0.2.
4.4.0|Maintenance|Update jackson-databind to 2.16.1.
4.4.0|Maintenance|Update log4j-core to 2.22.1.
4.4.0|Maintenance|Update google-oauth-client-jetty to 1.35.0.
4.5.0|Maintenance|Update to Java 21.0.3.