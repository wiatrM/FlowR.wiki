#List of gulp tasks
##Note: On a production deployment type a command with `--production` attribute.
Command | Description
--- | ---
gulp bower | Compiles all bower files, concat, minify (production), rev (production) and copy to `client/dist` folder 
gulp api| Compiles all project files concat, minify (production), rev (production) and copy to `client/dist/app` folder
gulp rebuild:bower | Rebuilds bower apps
gulp rebuild:app | Rebuild app
gulp inject | Inject built bower and app files to index.template.html, than saves to `/client/dist/index.html`
gulp build | Builds whole project 
gulp test:server | UT for server side
gulp test:api | API Integration tests
gulp test:all | UT and API tests