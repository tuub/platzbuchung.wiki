The app uses Webpack 4 for bundling its assets.

# JavaScript
The frontend is written in Vue2, a reactive JavaScript framework which interacts via API methods with the Laravel backend.

- The entry point for development is [resources/js/app.js](resources/js/app.js)
- After compilation you have one target file: [public/js/app.js](public/js/app.js)

# CSS
The styles are written in SASS, a CSS pre-processor.

- The entry point for development is [resources/sass/app.scss](resources/sass/app.scss)
- After compilation you have one target file: [public/css/app.css](public/css/app.css)

# Compilation
Fire up the following command:
````
npm run [dev/prod]
````
The `dev` option compiles the files to rather verbose target versions. The `prod` option generates minified target versions for better performance.  

For convenient development you can also use `npm run watch` which detects changes on the source files and compiles it on-the-fly.

# Logo
Your logo should go to `public/images`. We use a SVG version for better scaling. After placing your logo file you have to reference it in the `.env`file with the `APP_LOGO`option.
