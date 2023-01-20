# Noom API Test Cookbook
## Introduction
This document's purpose is to house best practices for api-tests and quick examples for to copy and paste parts or all to help get API tests running fast.
## When to write an API test
- Live API Tests are best for:
  - You want to catch issues when using all live dependencies: database, server and network calls
  - You want to catch issues from a user's scenario that can span multiple external dependencies
  - Example:
    - call Auth API -> Retrieve auth token -> call separate API with auth token
- Mocked or Stubbed API tests are best for:
  - Testing the API's functionality in isolation without need of live server or database
  - You want to catch issues before needing to deploy a server instance
  - You want to catch error scenarios
    - Controlling input to see how the API responds to unexpected/bad input.
    - Iterate fast through multiple input scenarios 
    - Try lots 
  - Running fast tests.
  - Catches issues before needing to deploy a server instance
## Basic API Test
```kotlin
// CurriculumServiceExtension.kt

// Extension that creates and passes the client to the test
class CurriculumServiceExtension : BaseClientExtension<CurriculumTaskServiceProto>(
    CurriculumTaskServiceProto::class.java
) {
    override fun getClientInstance(accessToken: String): CurriculumTaskServiceProto {
        val apiClient = ApiClient()
        apiClient.basePath = CurriculumApiTestContext.endpoint
        apiClient.setApiKeyPrefix("bearer")
        apiClient.setApiKey(accessToken)
        apiClient.readTimeout = 20000 // (ms) enough time for several cold hits to backend
        return CurriculumTaskServiceProto(apiClient)
    }
}

// CurriculumServiceTest.kt

class CurriculumServiceTest {
    @Test
    @ExtendWith(TestUserExtension::class, CurriculumServiceExtension::class)
    fun `Verify that tasks include standard trackers`(
        testUser: TestUserModel,
        curriculumClient: CurriculumTaskServiceProto
    ) {
        step(log = "Get Tasks")

        val curriculumClientResult = curriculumClient.getCurriculumTasks(
            testUser.accessCode,
            null,
            0,
            1,
            1,
            false,
            null
        )
        expected(log = "Verify Curriculum Task List is not Empty")
        assertTrue(curriculumClientResult.curriculumTasksList.isNotEmpty())
        expected(log = "Verify that a water logging assignment is in the list.")
        assertTrue(
            curriculumClientResult.curriculumTasksList.any {
                it.trackerAssignment.type == TrackerConfigurationProto.Tracker.Type.Value.WATER_LOGGING
            }
        )
    }
}
```
## Best Practices
### Naming Convention
- If a class is going to be a Junit Extension class, always end the class name with `Extension`
- All Test classes must end with `Test`
- Test Method names should use Kotlin's backticks to write user readable test name: example ```fun `Verify that tasks include standard trackers`()```
### Assertions
- Assertions should always have an assertion message about what a failure on this assert means. This allows for less frustration when looking from test logs on for failures.
- If you have multiple asserts around one action or object, try using [assertAll()](https://www.baeldung.com/junit5-assertall-vs-multiple-assertions) to help catch all the failures if there are multiple failures.
- Do not assert on specifics that the service under test does not control. Example, asserting against productSearch's trial list that it will return 2 trials, when the DB it pulls from is not isolated and controlled by this test. 
### Logging
- Use the api-automation-framework's `step()` and `expected()` functions to log what the test is doing and act as comments for the tests to help give structure to the test code. `step()` should be used before an action is taken with the message of what the action being taken is. `expected()` happens before an assert with the message of what is expected

## Test Output
- Where test logs and reports go is typically in S3. 
  - Here is an example of a github action step that puts the logs in S3 and then provides a McD link to view it:
  - ```- name: Upload logs
        if: always()
        id: logs
        run: |
          CURRENT_DATE_STRING=$(date +"%Y%m%d%H%M")
          # Get just the repo name for the path to the s3 bucket location
          LOG_PATH=noom-ci/api-test-results/community/${{ github.run_id }}_${CURRENT_DATE_STRING}
          aws s3 sync ./ s3://${LOG_PATH} --exclude "*" --include "*/build/reports/*" --include "*/build/test-results/*" > /dev/null

          # Print the links in the test logs.
          echo "To view the test logs in browser, click on the following:"
          # Enable '**' syntax. See https://stackoverflow.com/questions/28176590
          shopt -s globstar
          # The '|| echo' here silences the error if no index.html files are found
          ( ls */build/reports/**/index.html || echo ) | while read path_to_index; do
          LOG_LOCATION=https://mcd.noom.com/s3web/${LOG_PATH}/${path_to_index}
          echo $LOG_LOCATION

          # Setting the value to ENV to pass to the slack bots. I understand this can be overwritten if there are more indexes
          # but this was the least hassle to setup and run with for now.
          echo "LOG_LOCATION=$LOG_LOCATION" >> $GITHUB_ENV
          done```
