### Unit Tests:
 - For the purpose of unit tests, we tested the smaller functions that help in designing our API endpoints.
 - For example, for the endpoints `/movies` and `/tvshows`, we utilize `5 - 6` functions based on the endpoint to serve or display the json data.
 - We are testing these functions that help serve our API endpoints.
 - To invoke these tests, we call `npm test` in our `./backend` directory which runs all the corresponding unit tests in the test suites.
 - Location of these tests would be [`./backend/unit-tests/movies.test.js`](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/unit-tests/movies.test.js) and [`./backend/unit-tests/tvShows.test.js`](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/unit-tests/tvShows.test.js)
 - We completed the respective user-stories for `/movies` and `/tvshows` API endpoints and so we are passing all the test cases for these units.

### Integration Tests:
 - For the purpose of integration tests, we tested one API endpoint so far which integrates multiple function calls along with retreiving data from our database `firestore`. 
 - The endpoint we tested was `/nowplaying`.
 - To invoke these tests, we call `npm test` in our `./backend` directory which runs all the corresponding integration tests in the test suites.
 - Location of this test would be [`./backend/integration-tests/nowPlaying.test.js`](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/integration-tests/nowPlaying.test.js)
 - We completed the respective user-stories for `/nowplaying` API endpoint and so we are passing all the test cases for these integration tests.

### Test Doubles [Using Mock Objects]:
 - For the purpose of test doubles, we created mock objects for both our unit-tests and integration-tests so far, apart from the actual API calls generating actual objects we have made as described for the above two.
 - The endpoints we tested using mock objects were `/movies`, `/tvshows` and `/nowplaying` along with testing making actual API calls as described above.
 - To invoke these tests, we call `npm test` in our `./backend` directory which runs all the corresponding test-doubles in the test suites.
 - Location of these tests would be [`./backend/unit-tests/movies.mock.test.js`](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/unit-tests/movies.mock.test.js), [`./backend/unit-tests/tvShows.mock.test.js`](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/unit-tests/tvShows.mock.test.js) and [`./backend/integration-tests/nowPlaying.mock.test.js`](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/integration-tests/nowPlaying.mock.test.js)
 - We completed the respective user-stories for `/movies`, `/tvshows` and `/nowplaying` API endpoints and so we are passing all the test cases for these test-doubles.

### Acceptance Tests