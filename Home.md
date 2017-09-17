![logo.png](https://bitbucket.org/repo/9ppKbB7/images/3438364292-logo.png)



# My Movie Critic

## ** The Idea ** ##

**My Movie Critic** is a movie review website which provides reviews and ratings of movies. The website lists out ratings of movies by IMDB, RottenTomatoes, and MetaCritic. Exclusively the website also provides an aggregate rating of the movie using the existing ratings. This helps the user get a better idea about the movie. Critics for movie by various popular movie critics are also provided. The user can selectively choose the critics they want to look at. 

Movies are fun. Everyone watch movies, may be in different frequencies and intervals, but definitely it is a part of everybody's life. Not all movies are liked by a movie watcher. Sometimes a movie watcher expects something from a movie and ends up knowing that it was totally different from what they thought. To bridge the gap of movie watcher and knowing about the movie, a platform like movie rating website is very apt. Now-a-days, movie watcher must be very smart not to end up with disappointment of a wring movie choice. The existing websites are more than one in number and the user gets confused by different ratings by different websites. My Movie Critic computes the aggregate rating from these popular websites(IMDB,RottenTomatoes,MetaCritic) and provides the user with a much convincing movie rating. A good measure to know about the movies. 


# Installation

Node package manager(npm) is used to install the project files. NPM comes along with installation of node js. First clone the repository with following command:

```
$ git clone https://avinashbengeri@bitbucket.org/avinashbengeri/mymoviecritic.git/
```

Once the project files are available locally run the following command to get started:

```
npm install
```

This downloads and installs all the node dependencies in the local project folder. After getting all the dependencies installed, run the following command to start the server:

```
npm start
```

This will run the ng serve command internally and start the server for the project files. On a successful run open the browser and paste the below link in the URL:

```
localhost:4200
```

Now the application is running in the browser.


The above steps are to get the application running locally. In order to get live we need to deploy the application on a web platform and here are the steps to do it.

## ** Protractor for end-to-end Testing ** ##
We are going to use Protractor- end to end test framework for Angular applications.
# Setup
Use npm to install Protractor globally with:

```
npm install -g protractor
```
This will install two command line tools, protractor and webdriver-manager. Try running protractor --version to make sure it's working.

The webdriver-manager is a helper tool to easily get an instance of a Selenium Server running.
Now start up a server with
```
webdriver-manager start
```
This will start up a Selenium Server and will output a bunch of info logs.Further Protractor test will send requests to this server to control a local browser. 

# Run the test: Run test using
```
protractor conf.js
```


## ** Deploying Django on Heroku ** ##

We are going to deploy our website on Heroku. As a pre-requisite we need to have a heroku account and git installed. Also configure Heroku CLI. Below are the steps to deploy django project on heroku:

* Git clone the project repository :

```
git clone <repo url>
```

* Install dj-database-url gunicorn psycopg2 whitenoise :

```
pip install dj-database-url gunicorn psycopg2 whitenoise
```

* Create a requirements.txt file with python requirements(Run below command):

```
pip freeze > requirements.txt
```

* Create Procfile and add content:

```
web: gunicorn <django app name>.wsgi
```

* Create runtime.txt and add python version information(In this case it is python-3.5.2):

python-3.5.2

* In settings.py <app-name> folder, add below content:

```
import dj_database_url
db_from_env = dj_database_url.config(conn_max_age=500)
DATABASES['default'].update(db_from_env)

STATIC_URL = '/static/'
STATICFILES_DIRS = [
    os.path.join(BASE_DIR, "static"),
]
STATIC_ROOT = os.path.join(BASE_DIR, "staticfiles")
STATICFILES_STORAGE = 'whitenoise.django.GzipManifestStaticFilesStorage'
```

* In wsgi.py file add below content:

```
from whitenoise.django import DjangoWhiteNoise
application = DjangoWhiteNoise(application)
```

* Create a folder name "static" in where manage.py directory exists. Place all your static files in 'static/'' folder. If you do not have any then add empty file with any name(say ".keep") so that git track it otherwise it leads to error while deploying.

* Commit the project. Use below commands.

```
git add .
git status
git commit -m "Commit Message"
```

* Login into heroku. Create a new app using below command.

```
heroku create <your website name> 
git push heroku master
heroku open
```

**If deploying from github by linked github repository, then make sure to have static folder in the git, the "__init__.py" files in both django root folder as well as myapp folder. Failing to have either of these things leads to errors during deployment.****

## ** ts-lint- Typescript Linting ** ##
Installation :
```
npm install -g tslint typescript
```
Library:
```
npm install tslint typescript
```

## ** CompoDoc- Documentation Tool For Angular Applications ** ##
Compodoc is a documentation tool for your Angular application.
The goal of the tool is to generate a documentation for all the common APIs of Angular : modules, components, injectables, routes, directives, pipes and classical classes.

Install it with npm
```
npm i -g @compodoc/compodoc
```
Run command: Run it inside your angular2 application
```
npm i -g @compodoc/compodoc
```
You can then run an HTTP server in that folder, or launch the previous run command with the -s flag, and the tool will serve you the documentation, by default on http://localhost:8080

## ** Angular Developer Documentation ** ##
Angular Dev documentation is currently live and generated using compodoc.
The live link is - https://sangeeta2288-mymoviecriticdocs.herokuapp.com/documentation/index.html

## ** User Stories ** ##

```
1. As a website visitor I want to see list of movies in home page, in order to surf through the list of movies & find the movie of my interest.

2. As a website visitor I want to search for a movie, so that I can see the rating & reviews of that movie.

3. As a website visitor I want to make an advanced search based on various factors like movie title, genre, year, etc., so that I can find the movie I am looking for with minimum data I know about it.

4. As a website visitor I want to navigate across the website so that I can use various features provided by the website.

5. As a website visitor I want to contact the developer of the website, so that I can share concerns or suggestions about the website.

6. As a website visitor I want to register to the website, so that I can see movie reviews from custom critics of my choice.

7. As a registering user I want to key in my information, in order to register to the website.

8. As a registered user I want to login into the website, in order to get cutomized critics and reviews of movies.

9. As a registered user I key in my login credentials, in order to log in into the website.

10. As a registered user I want to see list of movies in home page, in order to surf through the list of movies & find the movie of my interest.

11. As a registered user I want to search for a movie, so that I can see the rating & reviews of that movie.


12. As a registered user I want to make an advanced search based on various factors like movie title, genre, year, etc., so that I can find the movie I am looking for with minimum data I know about it.

13. As a registered user I want to navigate across the website so that I can use various features provided by the website.

14. As a registered user I want to contact the developer of the website, so that I can share concerns or suggestions about the website.

15. As a registered user I want to select critics, so that I can get reviews from critics of my interest.

16. As a registered user I want to see my profile, so that I can learn about my current critic selection.

17. As a registered user I want to update my critics information, in order to get reviews from different critic.

18. As a registered user I want to log out from the website.

```
