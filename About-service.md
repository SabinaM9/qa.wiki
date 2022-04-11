TRT microservice is written on Python using Django REST.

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

{ “details”: {
 ….
 “mm/dd/yyyy” : { status: ”a”, noffailrues: “x” }
 “mm/dd/yyyy” : { status: ”b”, noffailrues: “y” }
 “mm/dd/yyyy” : { status: ”c”, noffailrues: “z” }
 ….
 }
“totalDaysfailed”: “N”
“verdict”: < verdict >
“lastFailureUnfixedDays” : “M”
}

***
The main logic is in the results/views.py file. Class `AddResultView` is for endpoint 1. It uses serializer `AddResultSerializer` for processing the data coming from the request and saving data to the database.

Class `GetResultsView` contains the logic for endpoint 2. Class processes, transforms and returns data in response for requested data. It returns 400 Error if the request doesn't contain required parameters in the URL.