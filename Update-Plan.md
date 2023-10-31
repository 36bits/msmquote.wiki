# Overview
* The intention is to release a major or minor update to **msmquote** every quarter, shortly after the release of the quarterly [OpenJDK 21 update](https://wiki.openjdk.org/display/JDKUpdates/JDK+21u).
* Patch updates will be released as needed outside of the major/minor release schedule.

# Timetable
msmquote version|Release date
-|-
4.2.0|Jul 2023
4.3.0|Oct 2023
4.4.0|Jan 2024
4.5.0|Apr 2024

# Proposed Updates
msmquote version|Category|Description
-|-|-
4.3.0|Change/enhancement|Handle stale quote data: set the Portfolio *Change* column to 0 when the received quote data is more than 5 days old.
4.3.0|Change/enhancement|Add capability to override automatic quote adjustment for either a currency or a combination of a currency and quote type.
4.3.0|Bug fix|Fix incorrect symbol truncation.
4.3.0|Bug fix|Fix issue preventing manual price updates and QIF import or manual entry of buy/sell transactions.
4.3.0|Maintenance|Update to Java 21.0.1.12.
4.3.0|Maintenance|Update google-api-services-sheets to v4-rev20230815.
4.3.0|Maintenance|Update jackson-databind to 2.15.3.
4.3.0|Maintenance|Update log4j-core to 2.21.1.
4.4.0|Maintenance|Update to Java 21.0.2.
4.5.0|Maintenance|Update to Java 21.0.3.