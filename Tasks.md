# Current tasks

### Gulp Tasks


```bash
$ gulp -T
```

```
 Requiring external module babel-register
 Tasks for ~\Garnj\gulpfile.babel.js

 ├── CopyCssL    Copies Css libs from _app/_assets/* to _app/assets/*
 ├── CopyImg     Copies Img files from _app/_assets/* to _app/assets/*
 ├── CopyJsL     Copies Js libs from _app/_assets/* to _app/assets/*
 ├── CopyLCss    Copies Css libs from node_modules/* to _app/_assets/*
 ├── CopyLJs     Copies Js libs from node_modules/* to _app/_assets/*
 ├── JklScripts  This tasks only handles _includes/_scripts.js
 ├── JsMini      This task minifies for production
 ├── JsConcat    Concats and creates all.js in assets for Jekyll
 ├── JsScripts   This will transpile custom Js
 ├── Jdev        Generates Jekyll buid from _app/* to _b/dev
 ├── Jprod       Builds Jekyll to _b/prod production ready
 ├── ImgMinify   Passes all img by imagemin
 ├── HtmlMinify  This task will minify Html
 ├── SassDev     Compiles Scss files and stream to Browser-Sync
 ├── SassProd    Compiles Scss minified and with Autoprefixer for prod
 ├── Clean       Cleans up _app/assets & _b/dev folders
 ├── PathsList   List all the paths used and where they point
 ├── LibsList    List all libs and respective paths in gulp/libs folder
 ├── WatchF      Watch for files changes and rebuilds
 ├── BSync       Creates server at http://127.0.0.1.xip.io:9999
 ├─┬ Serve       BrowserSync & Watch tasks only
 │ └─┬ <parallel>
 │   ├── BSync
 │   └── WatchF
 ├─┬ Setup       Puts everything in place so "gulp" can be run
 │ └─┬ <series>
 │   ├─┬ <series>
 │   │ ├── CopyLCss
 │   │ └── CopyLJs
 │   └─┬ <series>
 │     ├── PathsList
 │     └── LibsList
 ├─┬ CheckPaths  Lists all Paths and Files variables
 │ └─┬ <series>
 │   ├── PathsList
 │   └── LibsList
 ├─┬ CopyLibs    Copies libs listed on ./libs to app/_assets
 │ └─┬ <series>
 │   ├── CopyLCss
 │   └── CopyLJs
 ├─┬ Prod        This task builds and optimize everything for production
 │ └─┬ <series>
 │   ├── Clean
 │   ├── CopyCssL
 │   ├── CopyJsL
 │   ├── CopyImg
 │   ├── JsScripts
 │   ├── JsConcatP
 │   ├── Jprod
 │   └─┬ <parallel>
 │     ├── JsMini
 │     ├── SassProd
 │     ├── ImgMinify
 │     └── HtmlMinify
 └─┬ default     This tasks builds all for development
   └─┬ <series>
     ├── Clean
     ├── CopyCssL
     ├── CopyJsL
     ├── SassDev
     ├── CopyImg
     ├── JsScripts
     ├── JsConcat
     ├── Jdev
     └─┬ <parallel>
       ├── BSync
       └── WatchF
```

Every task can be called by itself using:

    gulp <taskname>

###  Ruby Tasks

This two task help you create post and pages:

  ```ruby
  rake post
  ```

&

  ```ruby
  rake page
  ```

This task will ask for the post ***front matter***:

  - ***Name***
  -  ***Post*** or ***Page excerpt***
  -  ***Tags***
  -  ***Layout***
