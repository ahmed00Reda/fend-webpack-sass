# Webpack and Sass Practice

Udacity's follow-on Webpack exercise for Sass and build configuration. This branch contains an Express demo, a Sass stylesheet, and separate development and production Webpack configurations.

Fork of [udacity/fend-webpack-sass](https://github.com/udacity/fend-webpack-sass) from the Front End Developer Nanodegree.

## Explore the code

- [Browser entry point](src/client/index.js) and [HTML template](src/client/views/index.html)
- [Development config](webpack.dev.js) and [production config](webpack.prod.js)
- [Express server](src/server/index.js), which serves the build on port 8080 and exposes a sample response at `/test`

The [Sass reference file](src/client/styles/resets.scss) is included. Follow the upstream lesson branches to see the complete Sass-loader and service-worker exercises.

## Run locally

Use a Node.js version compatible with this Webpack 4 exercise.

~~~sh
npm ci
npm run build-prod
npm start
~~~

Visit [localhost:8080](http://localhost:8080). To run the Webpack dev server, use `npm run build-dev`.
