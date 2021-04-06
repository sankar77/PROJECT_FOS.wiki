# Project Description:

Our app will be a web application that users can use to find information on their favorite movies and tv shows. A user can look up a specific movie/tv show and then view all it’s information, including a summary of the movie/show, cast members, reviews, and trailers. They can even leave their own reviews if they want to.

# Features:

On the homepage of our website, users will be able to view the most recent films, the top-rated films/tv shows, and live shows in a 5-hour span. Along with that, users will be able to filter the movies/shows on the home page by genre to fine-tune their selection. 

On the page of each movie or TV show, users will be able to view similar movies or TV shows. This page will also contain a summary of the film, people who worked on the show (actors, producers, writers, etc.), the IMDb rating, trailer, comments, and the top positive and negative reviews. 

On the homepage of our website, we can also find the user-specific information. If the user is a new user he/she can create a new account and if the user is a returning user, he/she can save his/her favorite movies to the watchlist. Also based on the user interests movies and TV Shows will be recommended on the users homepage as per genres/actors/directors/writers. Users can enroll or opt-out to email notifications for new/upcoming movies or TV shows.

# Tech Stack:
 
  - **Project Planning:** `Pivotal Tracker` <br>
  - **Frontend:** `ReactJS`, `React-Bootstrap`, and `Material-UI` <br>
  - **Backend:** `NodeJS`, `ExpressJS`, `Python` and `Cloud Firestore` <br> 
  - **Database:** `Cloud Firestore` <br>
  - **CI/CD:** `AWS Amplify`, `Heroku`, and `Github-Actions`  <br>
  - **Testing:** `Jest`, `Puppeteer` <br>
  - **API:** `TMDB and IMDB` <br>
  - **Messaging:** `RabbitMQ`

# Deploying the system:

  - Our frontend part is deployed on `AWS Amplify` for the frontend, a Git based workflow. AWS Amplify consists of five phases: <br>
 **`Provision`**: Used to connect to the codebase(Github) <br>
 **`Build`**: Used to build the project according to the build settings <br>
 **`Test`**: Used for running the test cases available <br>
 **`Deploy`**: Used for deploying the project to a publicly accessible URL <br>
 **`Verify`**: Used for verifying if the webpage is rendered properly across different form factors(IPad, Phone, Laptop) <br>

  - For the backend part, we deployed our backend server(API-endpoints) on `Heroku` by connecting the codebase's `main` branch to the Heroku app directly. 

 - For CI and testing, we have used `Github-Actions` by creating 2 separate workflows for frontend and backend.



# Design Decisions:
   
 In this project, we are inclined towards making significant design decisions in the frontend. There is a consensus that users will leave the website if a page takes more than 3 seconds to load. So we are also focusing on a seamless user experience. This includes efficient page redirects and loading content as part of overlays and modals. Also we are using the latest UI libraries available to ensure the best possible experience. 
 

# Processes for Coordination:

 For the purpose of this project, we have setup Pivotal Tracker to contain all the user stories and for tracking our progress. We also meet thrice a week  to touch base and update about the progress. One of the three meetings is a long meeting where we discuss about the current iteration and the other two meetings are about giving minor updates and clearing if there is any confusion in the requirements.

[Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2491387)

# Distribution of workload: 

 We came up with a list of features and user stories to be implemented as part of the project. Based on the personal preferences, the task is assigned equally between all the team members. We create branches for every major feature to be implemented. When all the sub features are implemented, a Pull Request is issued and needs to be reviewed and merged by the other team members. 

In the current iteration, we are focussing on functionality for non-registered user. The work split has been done as follows:

**`Manage Registration`**:`Tiffany Phan and Neel Katuri` <br>
**`Manage Homepage`**: `Sankaranarayanan Nagarajan` <br>
**`View TV Show/ Movies Details`**: `Abhinivesh Palusa and Mohan Dwarampudi`