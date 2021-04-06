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

- For the purpose of acceptance tests, we created a list of acceptance criteria based on the user stories for our web app that the user should be
  able to do and see when they launch our app. We created the acceptance tests to test with the acceptance criteria using Jest and
  Puppeteer.
- The acceptance criteria and tests that we have created are shown below. The numbered list represents the various acceptance criteria and the nested bulleted list represents the acceptance tests we created for each acceptance criteria. 

    1. User should see the navigation bar when they launch the app.
        - There should be 4 tabs in the navigation bar.
        - The first tab should be the "Home" tab.
        - The search button shows up successfully.
        - The search bar shows the correct placeholder.
    2. User should be able to search for a movie or TV show.
        - Searching for a movie should return a movie or a list of related movies.
        - When clicking on "More Details" on a movie, 4 sections of details should show up: the Summary, Genres, Production Companies, and Providers.
        - When clicking on "Cast Details", a list of multiple actors should show up.
        - When clicking on "Crew Members", a list of multiple crew members should show up.
        - When clicking on "Reviews", a list of reviews should show up.
        - When clicking on "Related Videos", a list of related videos to the movie should show up.
    3. User should be able to log into the website.
        - Inputting email and password to login fields should return user to home page.
        - Inputting wrong password should fail user to sign in.
    
- To invoke these tests, we call npm test in our `./frontend` directory, which runs all of the corresponding acceptance tests in the test suite.
- Locations of these tests are in [`./frontend/src/App.test.js`](https://github.com/sankar77/PROJECT_FOS/blob/main/frontend/src/App.test.js) and [`./frontend/src/components/MovieCard.test.js`](https://github.com/sankar77/PROJECT_FOS/blob/main/frontend/src/components/MovieCard.test.js)
- We have finished the respective user stories for our search, login, and homepage functionality for a non-registered user and so we are passing all 12 acceptance tests for the listed acceptance criteria. 