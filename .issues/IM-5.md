# IM-5: Import list exclusions logged as error

**Status:** OPEN
**Priority:** LOW
**Category:** Import & Post-Download
**Upstream:** [Whisparr/Whisparr#1011](https://github.com/Whisparr/Whisparr/issues/1011)

## Description

Import list exclusions are logged at error level instead of info/debug, cluttering logs with false alarms.

## Fix
- Change log level from Error to Info or Debug for expected exclusion events
