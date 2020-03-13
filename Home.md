<h1 id='languages'>Languages</h1>

* **[Русский](#шо-ита-ru 'Русский')**

------------

<h1 id='шо-ита-ru'>Шо ита? [RU]</h1>

**[↑ To the top](# '↑ To the top')**

**Webpack-loader** — это плагин для организации работы с [Webpack](https://webpack.js.org/ 'Webpack').

<h2 id='краткая-инструкция'>Краткая инструкция</h2>

<h3 id='установка'>Установка</h3>

Для установки плагина используйте команду:

```
npm i -D whiteGloom/webpack-loader
```

[↑ Наверх](# '↑ Наверх')

------------

<h3 id='импорт'>Импорт</h3>

**CommonJS:**

```
var WebpackLoader = require('webpack-loader').default;
```

**ES6+:**

```
import WebpackLoader from 'webpack-loader';
```

[↑ Наверх](# '↑ Наверх')

------------

<h3 id='использование'>Использование</h3>

Для создания экземпляра плагина используйте:

```
new WebpackLoader();
```

[↑ Наверх](# '↑ Наверх')

------------

<h2 id='примеры'>Примеры</h2>

```js
const workspace = process.cwd();
const wl = new WebpackLoader();

wl.makeNewConfig('major', {
  entry: `${workspace}/index.js`,
  output: {
    filename: 'production.js',
    path: `${workspace}/dist/`
  }
});

wl.makeNewConfig('minor', [
  {
    entry: `${workspace}/index.js`,
    output: {
      filename: 'test.js',
      path: `${workspace}/tests/` 
    } 
  },
  {
    entry: `${workspace}/test.js`
  }
]);

wl.start(['major, minor'], ['devServer'])
```

[↑ Наверх](# '↑ Наверх')

------------

<h2 id="всё">Всё.</h2>

**-whiteGloom**

![Haaloo](https://whitegloom.github.io/Telebreeze-test/static/images/some.jpeg)