## Permissions
* **View:** Viewer
* **Edit:** Engineer, Manager, Admin

## How to Open
1. Menu Bar > Test Runs > Select Test Run

## Actions
* PDF Report - navigation to [PDF Report](https://github.com/aquality-automation/aquality-tracking/wiki/PDF-Report)
* Compare With - navigation to [Compare Test Runs](https://github.com/aquality-automation/aquality-tracking/wiki/Compare-Test-Runs)
  * Previous Test Run
  * Select Test Run ...
* Search by Fail Reason in project
  * Open header by clicking on 'V' symbol OR by Right click on Fail Reason in the Results table 
  * Input fail reason, part of fail reason or regular expression of fail reason
  * Click on (.*) if you entered regular expression
  * Choose limit of results
  * Click Search

## Graphs
* Status rate of tests
* Resolutions rate of tests
* Test statuses: Failed, Passed, Not Executed, In Progress, Pending
* Resolutions can be created in [Project Resolutions](https://github.com/aquality-automation/aquality-tracking/wiki/Project-Resolutions)

## Tests table
* Bulk change - possibility to set Resolution, Assignee and Comment for several test results in one click
  * Select necessary test results
  * Set values in the appeared row under filters
* Double click on Fail Reason cell will expand fail reason
* Export to CSV - save current results from the table as .*csv file
* Open [Test Result View](https://github.com/aquality-automation/aquality-tracking/wiki/Test-Result-View) by clicking on a row
* Resolution column - set resolution for failed test result
* Comment column - you can add comment for each test result
* Debug column - if true, the test result will not be include in statistic of the test run

## Fields
* Build Name
* Milestone
* Executor
* Debug Testrun - if true, this test run will not be included in general statistics in [Project View](https://github.com/aquality-automation/aquality-tracking/wiki/Project-View)
* CI Build - name of the build in CI
* Test Suite
* Execution Environment - environment, where tests was started
* Duration - duration of whole test run
* Start Time