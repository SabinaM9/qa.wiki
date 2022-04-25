TRT microservice is written on Python using Django REST Framework.

The main logic is in the results/views.py file. **Class `AddResultView`** is for endpoint 1. It uses serializer `AddResultSerializer` for processing the data coming from the request and saving data to the database.

**Class `GetResultsView`** contains the logic for endpoint 2. Class processes, transforms and returns data in response for requested data. It returns 400 Error if the request doesn't contain required parameters in the URL.

***

This microservice is aimed to track how much reliable tests QA engineers write.
It is intended to track all test executions and give us overall picture of test-suites
stability for each development squad. TRT has 2 endpoints.

**Endpoint 1**
Is used to store squad testing results to analyse them later.

[1] POST /addTestResult

Params:
*  squad: string
* failedTests: int
* status: on of [“passed”,”failed”]

**Endpoint 2**
Returns data about tests of a given squad over period of given time.

[2] GET /testResults

Params:
* squad: string
* daysToFollow: int

Returns JSON

<img width="347" alt="Снимок экрана 2022-04-25 в 12 15 04" src="https://user-images.githubusercontent.com/71548098/165059025-b8e43c20-ab86-4bf2-a3ec-2f0cf55f7edd.png">

Where
- “totalFailedDays” is cumulative sum of number of dates when tests failed
- The verdict is “unstable” if tests are failing 10-70% in given period, “unusable” - if tests are failing 0% or more than 70%, and verdict is “stable” if tests are failing 1-10% in the given time frame.
- “lastFailureUnfixedDays” is a metric that shows how many days the last failure went unfixed
