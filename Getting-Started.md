#### Prerequisite
Before you start, please read [Prerequisite](https://github.com/johnenrickplenos/central711/wiki/Prerequisite) to lessen the brain damage

# Getting Started
### Definition of terms
Project Folder - refers to the project folder where the source code is placed. _e.g central711_  

## Application Development Requirement
1. MySQL + Phpmyadmin, it doesnt have to be xampp
2. Able to install Laravel 5. Refer to this [Guide](https://laravel.com/docs/5.4/installation)
3. Node Package Manager (npm). Refer to this [Guide](https://docs.npmjs.com/getting-started/installing-node)
4. Able to install Vue-webpack. Refer to this [Guide](https://github.com/vuejs-templates/webpack)

## Forking the project
Fork the project instead of cloning in order to make a _pull request_. Then follow the steps below:
1. go to _projectFolder/api_
  1. run command: `composer install`
  2. run command: `composer update`
  3. open phpmyadmin and create the database.
  4. edit `.env` and configure the database name, user, and password.  
  _**Note**: Do not change app/config/database_
  5. run command `php artisan key:generate`
  6. run command: `php artisan migrate`
  7. run command: `php artisan db:seed`
  8. run command: `php artisan serve`
  9. visit `localhost:8080` if you see laravel homepage everything is fine
2. go back to root folder
  1. run command: `npm install`
  2. run command: `npm update`
  3. run command: `npm run dev`
3. Visit `localhost:8080`, if you see the log in page ang no error in console, your done

## Start Coding
Before you start coding be sure to understand the [Conceptual Framework](https://github.com/johnenrickplenos/central711/wiki/Conceptual-Framework)  
After you understand the concept, orient yourself with the [File Structure](https://github.com/johnenrickplenos/central711/wiki/File-Structure)  
Lastly order coffee or frappe

## Getting into Action
### Creating an API
To start creating an API refer to [API Development](https://github.com/johnenrickplenos/central711/wiki/API-Development)
### Front End Development
To start developing in front end refer to [Front End Development](https://github.com/johnenrickplenos/central711/wiki/FrontEnd-Development)
