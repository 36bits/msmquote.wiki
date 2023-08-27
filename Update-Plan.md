# Plan
* The intention is to release a major or minor update to **msmquote** every quarter, shortly after the release of the quarterly [OpenJDK 17 update](https://wiki.openjdk.org/display/JDKUpdates/JDK+17u).
* Patch updates will be released as needed outside of the major/minor release schedule.

# Timetable
Proposed msmquote version|Release date
-|-
4.2.0|Jul 2023
4.3.0|Oct 2023
4.4.0|Jan 2024
4.5.0|Apr 2024

# Proposed Updates
msmquote version|Category|Component|Description
-|-|-|-
4.3.0|Change/Enhancement|msmcore|Handle stale quote data: sets the Portfolio *Change* column to 0 when the received quote data is more than 5 days old.
4.3.0|Change/Enhancement|msmquote|Add capability to override automatic quote adjustment for either a currency or a combination of a currency and quote type.
4.3.0|Bug Fix|msmcore|Fix incorrect symbol truncation.
4.3.0|Maintenance|msmquote|Update google-api-services-sheets to v4-rev20230808-2.0.0.
4.3.0|Maintenance|Java|Update to 17.0.9.
4.4.0|Maintenance|Java|Update to 17.0.10.
4.5.0|Maintenance|Java|Update to 17.0.11.