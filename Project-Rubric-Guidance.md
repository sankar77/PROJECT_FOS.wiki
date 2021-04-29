## A level work

* **Web Application Basic Form, Reporting**
  * [Location of Code](https://github.com/sankar77/PROJECT_FOS/blob/main/frontend/src/components/Login.js)
  * Path from root directory - `./frontend/src/components/Login.js`
  * Near lines 43 to 70 in the above-mentioned code file -- `Login form`

* **Data Collection Batch Worker**
  * [Location of Code](https://github.com/sankar77/PROJECT_FOS/blob/main/collector/index.js)
  * Path from root directory - `./collector/index.js`
  * Near lines 25 to 30 in the above-mentioned code file -- `Scheduler`

* **Data Analyzer**
  * [Location of Code](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/controllers/movies.js)
  * Path from root directory - `./backend/controllers/movies.js`
  * Near lines 106 to 130 in the above-mentioned code file -- `Sentiment Analyzer`

* **Unit Tests**
  * A clear description of unit tests is mentioned in the [Testing](https://github.com/sankar77/PROJECT_FOS/wiki/Testing) wiki page. Please click on [Testing](https://github.com/sankar77/PROJECT_FOS/wiki/Testing) to read about unit tests.

* **Data Persistence Any Data Store**
  * [Location of Code](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/controllers/nowPlaying.js)
  * Path from root directory - `./backend/controllers/nowPlaying.js`
  * Near lines 39 to 52 in the above-mentioned code file -- `Firestore`

* **Rest Collaboration Internal or API Endpoint**
  * [Location of Code](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/controllers/movies.js)
  * Path from root directory - `./backend/controllers/movies.js`
  * Near lines 22 to 68 in the above-mentioned code file -- `TMDB API Endpoint`

* **Product Environment**
  * Package files - [backend](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/package.json), [data-collector](https://github.com/sankar77/PROJECT_FOS/blob/main/collector/package.json), [frontend](https://github.com/sankar77/PROJECT_FOS/blob/main/frontend/package.json)
  * Heroku buildpacks, add-ons added and environment setup - `sub-directory`, `node.js`, `aws-cli`, `heroku-scheduler`, `new-relic`
  * Application Internal Endpoints Examples - [backend](https://movies-tmdb-api.herokuapp.com/tvshows/1402), [data-collector](https://movies-collector.herokuapp.com/)
  * Application Frontend Deployment URL - [frontend](https://main.d8jk9hp5txm1j.amplifyapp.com/)

* **Integration Tests**
  * A clear description of integration tests is mentioned in the [Testing](https://github.com/sankar77/PROJECT_FOS/wiki/Testing) wiki page. Please click on [Testing](https://github.com/sankar77/PROJECT_FOS/wiki/Testing) to read about integration tests.

* **Using Mock Objects or any Test Doubles**
  * A clear description of mock objects or test doubles is mentioned in the [Testing](https://github.com/sankar77/PROJECT_FOS/wiki/Testing) wiki page. Please click on [Testing](https://github.com/sankar77/PROJECT_FOS/wiki/Testing) to read about mock objects or test doubles tests.

* **Continuous Integration**
  * [Location of Code](https://github.com/sankar77/PROJECT_FOS/tree/main/.github/workflows)
  * Path from root directory - `./.github/workflows`
  * Two separate files for `frontend` and `backend` -- `Github Actions`

* **Production Monitoring Instrumenting**
  * [Location of Code](https://github.com/sankar77/PROJECT_FOS/blob/main/backend/newrelic.js)
  * Path from root directory - `./backend/newrelic.js`
  * Some Screenshots below
    - ![Analysis-1](https://i.ibb.co/9hL6KJN/Analysis-1.jpg)
    - ![Analysis-2](https://i.ibb.co/DWfRBbT/Analysis-2.jpg)
    - ![Analysis-3](https://i.ibb.co/8KmP1T7/Analysis-3.jpg) 

* **Acceptance Tests**
  * A clear description of acceptance tests is mentioned in the [Testing](https://github.com/sankar77/PROJECT_FOS/wiki/Testing) wiki page. Please click on [Testing](https://github.com/sankar77/PROJECT_FOS/wiki/Testing) to read about acceptance tests.

* **Event Collaboration Messaging**
  * [Location of Code](https://github.com/sankar77/PROJECT_FOS/blob/main/collector/controllers/collector.js)
  * Path from root directory - `./collector/controllers/collector.js`
  * Near lines 75 to 102 in the above-mentioned code file -- `AWS SQS Message Queue`

* **Continuous Delivery**
  * [backend endpoint example](https://movies-tmdb-api.herokuapp.com/tvshows/1402) using `Heroku`
  * [frontend](https://main.d8jk9hp5txm1j.amplifyapp.com/) using `AWS Amplify`
  * [data-collector endpoint example](https://movies-collector.herokuapp.com/) using `Heroku`