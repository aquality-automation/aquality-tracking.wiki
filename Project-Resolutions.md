## Permissions: 
* **View:** Global Admin, Coordinator, Project Admin, Project Manager
* **Edit:** Global Admin, Coordinator, Project Admin, Project Manager

## How to Open
1. Menu Bar > User Name > Administration
1. Side Bar > Resolutions

## What is it?
Resolution - definition of cause of the failed or not executed test. Consists of Name and Color. Color will be used to define is this test flacky or not.

There are 5 colors for resolutions:
1. **Danger** (Red) - test was failed because of Issue in Application under test 
1. **Info** (Light Blue) - failure is not related to Application, Environment or Test it self, but related to 3rd party Application. Will be marked as `Other` in statistics.
1. **Primary** (Blue) - the failure was not investigated yet
1. **Success** (Green) - expected failure. Will be marked as `Other` in statistics.
1. **Warning** (Orange) - failed because of Test, Test Design or Environment issue. Will be marked as `Test Issue` in statistics.

The Resolutions Table always includes 5 global resolutions. **These resolutions are not editable**.
1. **Not Assigned** (Primary)
1. **Application Issue** (Danger)
1. **Environment Issue** (Warning)
1. **Test Issue** (Warning)
1. **Test Design Issue** (Warning)

## Resolutions Page
* Select Project - Autocomplete Field with available Projects. Select the project for Resolutions editing.
* To create Resolutions click Row with Plus.
* Resolutions can be edited inline
* Resolutions can be removed by button in Action columns (Will be replaced with Not Assigned resolution for places where already used)

