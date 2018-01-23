初次使用 npm script

> 参考教程：https://css-tricks.com/why-npm-scripts/

构建工具可能存在的问题：

- 因为一些构建工具可能不存在对应的插件
- 插件可能会使用一些旧的版本，不是很匹配当前文档
- 错误不容易被处理

---

处理文件，build任务组合

- 处理样式
  - SCSS => CSS
  - CSS ==(PostCSS)==> CSS
- 处理JAVASCRIPT
  - lint Javascript
  - uglify js file
- 处理图片
  - compress pic
  - SVG Sprites

静态服务器

    "serve": "browser-sync start --server --files 'dist/css/*.css, dist/js/*.js'"

检测变化

    "watch:css": "onchange 'src/scss/*.scss' -- npm run build:css",
    "watch:js": "onchange 'src/js/*.js' -- npm run build:js",

并行运行脚本

     "watch:all": "parallelshell 'npm run serve' 'npm run watch:css' 'npm run watch:js'"

---

最后的package.json:

    	"clean": "rimraf dist/{css/*,js/*,images/*}",
        "autoprefixer": "postcss -u autoprefixer -r dist/css/*",
        "scss": "node-sass --output-style compressed -o dist/css src/scss",
        "lint": "eslint src/js || true",
        "lint-scss": "stylelint src/scss/*.scss --syntax scss || true",
        "uglify": "mkdirp dist/js -p && uglifyjs src/js/*.js -m -o dist/js/app.js && uglifyjs src/js/*.js -m -c -o dist/js/app.min.js",
        "imagemin": "imagemin src/images/* -o dist/images",
        "icons": "svgo -f src/images/icons -o dist/images/icons && svg-sprite-generate -d dist/images/icons -o dist/images/icons/sprite.svg",
        "serve": "browser-sync start --server --files \"dist/css/*.css, dist/js/*.js, **/*.html, !node_modules/**/*.html\"",
        "build:css": "run-s lint-scss scss autoprefixer",
        "build:js": "run-s lint uglify",
        "build:images": "run-s imagemin icons",
        "build": "run-s build:*",
        "watch:css": "onchange \"src/scss\" -- run-s build:css",
        "watch:js": "onchange \"src/js\" -- run-s build:js",
        "watch:images": "onchange \"src/images\" -- run-s build:images",
        "watch": "run-p serve watch:*",
        "postinstall": "run-s build watch"

---

注：

照着教程我也遇到了一些问题，列表如下：

- parallelshell 命令 运行多个 npm script 命令的时候，用单引号对命令进行包裹，但是不行，只能通过反斜杠进行转译
- imagemin 命令行教程里面是加了 -p 参数，会导致插件未找到的错误，请去掉。
- browser-sync命令会先于构建脚本运行，亦或者是其他什么原因，同步会慢一步，这时候需要将目标文件夹的东西删除。
- node-sass 我有一个需求就是可以编译多个文件，但是不在同一个文件夹里，但是node-sass命令行对于input只能是单一个文件或者是目录，如果你指定了输入目录，那么你一定得指定输出目录。
- UglifyJS 就可以处理多个入口文件
- npm 脚本有pre和post两个钩子。执行npm run build的时候，会自动按照下面的顺序执行。
      npm run prebuild && npm run build && npm run postbuild
  
  
