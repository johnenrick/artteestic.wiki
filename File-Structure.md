# File Structure
* Project File Structure
  * [api](#api)
  * src _// contains the source code of the application_
    * [assets](#assets)  _// controllers the assets that are made or imported_
      * img
      * js _// contains js files_
      * [min](#min) _// contains js files that are minified. This folder is also ignored in eslint_
      * [style](#style)
    * [components](#components)
    * [helpers](#helpers) _// contains functions that has specific purpose_
    * [modules](#modules) _// contains the module files_
    * [router](#router) _contains file related to routers_
    * [services](#services) _contains files for services_

## api
The api contains the laravel application that provides API for the application

## src
Contains the front end source code

### assets
Contains code that are imported and accessible globally such as libraries, jQuery 3rd paprty plugins, style theme

#### min
Contains js files that are minified. This folder is also ignored in eslint due to minification

#### style
Style contains css,scss file that can be used anywhere in the module. Styles that are specific to a module such as spacing must be placed in `<style scoped></style>`

## components
Contains _component_ that can be used in any module. It can be viewed as a plugin that are created by the developer but not imported from other projects.  
 _**Note**: italized "component" refers to the vue js component_

## helpers
Contains functions that has specific purpose that can use in [components](#components) or [modules](#modules)

## modules
Contains the _components_ for modules.   
 _**Note**: italized "component" refers to the vue js component_

##router
Contains routing related codes such as importing the helpers and services. It also contains the router for page navigation.  
Router can be divided into three parts,
* index.js - contains the _Router_ and importing of npm packages such as jquery and bootstrap
* module_routes - contains the route object for the router
* helpers.js - import all the helper from [helpers](#helpers)

## services
Contains code that has specific function in the application. Unlike helper, services can run on its own without being called by a component or module