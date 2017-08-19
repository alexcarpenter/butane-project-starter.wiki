`npm i critical fancy-log chalk`

Update `package.json`

```json
{
  "name": "butane",
  "version": "1.0.0",
  "scripts": {
    "start": "NODE_ENV='development' gulp watch",
    "build": "NODE_ENV='production' gulp build",
    "lint": "stylelint \"**/*.scss\" --syntax scss",
    "test": "standard --verbose | snazzy"
  },
  "paths": {
    "styles": {
      "entry": "./src/stylesheets/main.scss",
      "glob": "./src/stylesheets/**/*.scss",
      "dest": "public/assets/css"
    },
    "scripts": {
      "glob": "./src/javascripts/**/*.js"
    },
    "images": {
      "glob": "./src/images/**/*",
      "dest": "./public/assets/img"
    },
    "icons": {
      "glob": "./src/icons/**/*",
      "dest": "./public/assets/icons"
    },
    "static": {
      "glob": "./src/static/*",
      "dest": "./public"
    },
    "fonts": {
      "glob": "./src/fonts/*",
      "dest": "./public/assets/fonts"
    }
  },
  "urls": {
    "production": "http://domain.com/",
    "local": "http://domain.local/"
  },
  "critical": [
    {
      "url": "",
      "template": "index"
    },
    {
      "url": "offline",
      "template": "_pages/offline"
    },
    {
      "url": "404",
      "template": "_pages/404"
    }
  ],
  "devDependencies": {
    "babel-eslint": "^6.1.2",
    "babel-loader": "^7.0.0",
    "babel-plugin-syntax-object-rest-spread": "^6.13.0",
    "babel-plugin-transform-class-properties": "^6.10.2",
    "babel-plugin-transform-object-assign": "^6.8.0",
    "babel-plugin-transform-object-rest-spread": "^6.8.0",
    "babel-preset-es2015": "^6.9.0",
    "babel-register": "^6.11.6",
    "browser-sync": "^2.13.0",
    "chalk": "^2.1.0",
    "critical": "^0.9.0",
    "del": "^3.0.0",
    "eslint": "^4.3.0",
    "eslint-config-standard": "^10.2.1",
    "eslint-loader": "^1.9.0",
    "eslint-plugin-import": "^2.7.0",
    "eslint-plugin-promise": "^3.5.0",
    "eslint-plugin-standard": "^3.0.1",
    "fancy-log": "^1.3.0",
    "fontfaceobserver": "^2.0.13",
    "gulp": "^3.9.1",
    "gulp-autoprefixer": "^4.0.0",
    "gulp-babel": "^6.1.2",
    "gulp-cssnano": "^2.1.2",
    "gulp-imagemin": "^3.3.0",
    "gulp-sass": "^3.1.0",
    "gulp-sourcemaps": "^2.6.0",
    "gulp-stylelint": "^4.0.0",
    "gulp-svgstore": "^6.1.0",
    "husky": "^0.14.3",
    "lazysizes": "^4.0.0-rc3",
    "run-sequence": "^2.1.0",
    "sass-mq": "^3.3.2",
    "snazzy": "^7.0.0",
    "standard": "^10.0.2",
    "stylelint": "^8.0.0",
    "stylelint-scss": "^2.0.0",
    "sw-precache": "^5.2.0",
    "webpack": "^2.6.0"
  },
  "standard": {
    "ignore": [
      "public/*",
      "gulpfile.babel.js",
      "webpack.config.js"
    ]
  }
}
```

Update `gulpfile.babel.js`

```js
import gulp from 'gulp'
import sass from 'gulp-sass'
import autoprefixer from 'gulp-autoprefixer'
import cssnano from 'gulp-cssnano'
import stylelint from 'gulp-stylelint'
import webpack from 'webpack'
import webpackConfig from './webpack.config'
import imagemin from 'gulp-imagemin'
import svgstore from 'gulp-svgstore'
import sourcemaps from 'gulp-sourcemaps'
import swPrecache from 'sw-precache'
import cp from 'child_process'
import gutil from 'gulp-util'
import critical from 'critical'
import fancyLog from 'fancy-log'
import chalk from 'chalk'
import sequence from 'run-sequence'
import del from 'del'
import BrowserSync from 'browser-sync'
import pkg from './package'

const browserSync = BrowserSync.create()

gulp.task('clean', () => {
  return del(['./public/assets/'])
})

gulp.task('styles', ['styles-lint'], () => {
  return gulp.src(pkg.paths.styles.entry)
    .pipe(gutil.env.NODE_ENV !== 'production' ? sourcemaps.init() : gutil.noop())
    .pipe(sass())
    .pipe(autoprefixer(['last 2 versions', '> 5%'], { cascade: true }))
    .pipe(gutil.env.NODE_ENV !== 'production' ? sourcemaps.write('maps') : gutil.noop())
    .pipe(gutil.env.NODE_ENV === 'production' ? cssnano() : gutil.noop())
    .pipe(gulp.dest(pkg.paths.styles.dest))
    .pipe(browserSync.stream({ match: '**/*.css' }))
})

gulp.task('styles-lint', () => {
  return gulp.src(pkg.paths.styles.glob)
    .pipe(stylelint({
      reporters: [
        {formatter: 'string', console: true}
      ]
    }))
})

gulp.task('scripts', (callback) => {
  const myConfig = Object.assign({}, webpackConfig)

  webpack(myConfig, (err, stats) => {
    if (err) throw new gutil.PluginError('webpack', err)
    gutil.log('[webpack]', stats.toString({
      colors: true,
      progress: true
    }))
    browserSync.reload()
    callback()
  })
})

gulp.task('images', () => {
  return gulp.src(pkg.paths.images.glob)
    .pipe(imagemin({
      progressive: true,
      interlaced: true,
      multipass: true,
      svgoPlugins: [
        { cleanupListOfValues: { floatPrecision: 2 } },
        { cleanupNumericValues: { floatPrecision: 2 } },
        { convertPathData: { floatPrecision: 2 } }
      ]
    }))
    .pipe(gulp.dest(pkg.paths.images.dest))
})

gulp.task('icons', () => {
  return gulp.src(pkg.paths.icons.glob)
    .pipe(imagemin({
      progressive: true,
      interlaced: true,
      multipass: true,
      svgoPlugins: [
        { cleanupListOfValues: { floatPrecision: 2 } },
        { cleanupNumericValues: { floatPrecision: 2 } },
        { convertPathData: { floatPrecision: 2 } }
      ]
    }))
    .pipe(svgstore())
    .pipe(gulp.dest(pkg.paths.icons.dest))
})

gulp.task('files', () => {
  return gulp.src(pkg.paths.static.glob)
    .pipe(gulp.dest(pkg.paths.static.dest))
})

gulp.task('fonts', () => {
  return gulp.src(pkg.paths.fonts.glob)
    .pipe(gulp.dest(pkg.paths.fonts.dest))
})

gulp.task('criticalcss', ['styles'], (callback) => {
  doSynchronousLoop(pkg.critical, processCriticalCSS, () => {
    callback()
  })
})

gulp.task('generate-service-worker', (callback) => {
  const rootDir = 'public'

  swPrecache.write(`${rootDir}/service-worker.js`, {
    staticFileGlobs: [rootDir + '/**/*.{js,css,png,jpg,gif,svg,woff2,woff}'],
    stripPrefix: rootDir
  }, callback)
})

gulp.task('watch', () => {
  browserSync.init({
    notify: false,
    server: { baseDir: 'public/' },
    // proxy: 'butane.local'
  })

  gulp.watch(pkg.paths.styles.glob, ['styles'])
  gulp.watch(pkg.paths.scripts.glob, ['scripts'])
  gulp.watch(pkg.paths.images.glob, ['images'])
  gulp.watch(pkg.paths.icons.glob, ['icons'])
})

gulp.task('build', () => {
  sequence('clean', ['criticalcss', 'scripts', 'images', 'icons', 'fonts', 'files'])
})

function doSynchronousLoop (data, processData, done) {
  if (data.length > 0) {
    const loop = (data, i, processData, done) => {
      processData(data[i], i, () => {
        if (++i < data.length) {
          loop(data, i, processData, done)
        } else {
          done()
        }
      })
    }
    loop(data, 0, processData, done)
  } else {
    done()
  }
}

function processCriticalCSS (element, i, callback) {
  const criticalSrc = pkg.urls.local + element.url
  const criticalDest = pkg.paths.templates.dest + element.template + '_critical.min.css'

  fancyLog('-> Generating critical CSS: ' + chalk.cyan(criticalSrc) + ' -> ' + chalk.magenta(criticalDest))
  critical.generate({
    src: criticalSrc,
    dest: criticalDest,
    inline: false,
    ignore: [],
    base: './public/',
    css: [
        './public/assets/css/main.css',
    ],
    minify: true,
    width: 1200,
    height: 1200
  }, (err, output) => {
    callback()
  })
}
```