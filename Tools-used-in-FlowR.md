#Backend
+ For main server we choose [node.js 6.3.x](https://nodejs.org/en/).
+ Middleware for creating REST API is under discusion. Main candidates are:
    - [Restify](https://github.com/restify/node-restify) - fast and stable REST middleware, not much helpers. A lot of own coding (routers, models etc.) but more control.
    - [LoopBack](http://loopback.io/getting-started/) - *framework* for building REST servers - own file structure, API explorer and model/security features. Save a lot of work but less controll (slower? - to confirm)

#Frontend 
+ On top of the website client will be [Angular](https://angularjs.org/)
+ [Gulp](http://gulpjs.com/) will be responsible for building client (minifing, uglifing etc), translations and running tests. Gulp will automatically agregate main files from Bower source list and attach to index.html file. More about gulp tasks here: [[Gulp Tasks|Gulp Tasks]]
+ [Bower](http://gulpjs.com/) will be responsible for managing  client packages

#Testing 

