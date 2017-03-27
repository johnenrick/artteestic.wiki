# Conceptual Framework
The application is divided into two parts, **Back End: [Laravel 5](https://laravel.com/docs/5.4/installation)** and **Front End: [vue-webpack](http://vuejs-templates.github.io/webpack/)**. This two parts can communicate through AJAX and uses API Structure.

![Diagram](https://lh3.googleusercontent.com/hpe8EfeMl6tGpuQRPmmzK4tDFkd4qDX-gNug7-uAUT7MPyQX-z-5kSPxCBuHgY0C0pid6j9-Lgj0C-niBxJp7XuNeCzwESegOdEk5LIFlOsO9SuCh__CC7xH2S6_d6abZbhh2Gyy6E0HbaAW0Hw50n8QVBT41BQKBHeFhaibuWrJ1-YGANmvvjcE-eBEa0COxglUXeJstLxHzU_4S6-Fp6i8w7t-BMDP1h4KBIX1_FpTkjsZ_1EFsGQo8vWskASNiZOYneSuuud53RNcG7TSKh_oelC69QwWgfC9tE8e8tKhri-Y8TjlF-AA2RKcy3XwKRMPFrTcMi7VsvITn4eMtZbrGbxm7v3yBOyHf2zYLuqe47k3cTtTCUheTaMBAsBz4V1_dBYfNBzm4ZdRDaw_VUQc5oDGvEv0911qO3ThaLOSxPKT6IPV8dtFXlb2g3TDoC-DAG6InF8-e9aCNaM_EGx_-qE48x_tMySxkRRWov5aLY1pLZ5L-1SEmJL3tOhNRFB0Y51WwOI4Z3SlYTJ0ASjV_seWGb9Vk5eItZk_l2AbcMPSJwTh3H7S1yGjJEjPrw3VfvjF=w1920-h944)

## Back End
Back End only handles API requests. It is built using Laravel 5 framework and follows the MVC model where view is a JSON encoded response

### API Route
API route handles the routing of all API requests and add an additional security layer with token based authentication using [jwt-auth](https://github.com/tymondesigns/jwt-auth). The request must pass the Access Control Filter to proceed to the [API Controller]()
### Database
Database operations can only be handled with [Eloquent API Model]()

## Front End
Front End serves the documents to the client. It uses vue-webpack boilerplate.

### Helper
Helpers are functions that has specific functions that can be called anywhere in the component or module. It is dependent with its caller and cannot run in the background
#### API Helper
API helper is a helper that handles all the api requests. It is used instead of using native or jQuery AJAX.

### Services
Services are functions that can run without being called by a component or module. It can also run in the background.

### Modules
Module is a group of functionality and components. It is the content in every pages. It can call services and helpers
#### Components
Components is a _component_ that can be used by different modules. It act as a plug in or widget. Just like module, it can also use services and helpers

_**Note:** Italized component refers to the vue component_