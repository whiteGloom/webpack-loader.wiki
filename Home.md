<h1>Wiki is in process.</h1>

***

***

<h1 id='what-is-it'>What is it?</h1>

**[↓ To navigation](#navigation '↓ To navigation')**

**Webpack-loader** — the plugin for organizing work with [Webpack &#10150;](https://webpack.js.org/ 'Webpack').

<h2 id='navigation'>Navigation</h2>

* **[What is it?](#what-is-it 'What is it?')**
    * **Navigation**
    * **Short instruction:**
        * **[Installation](#installation 'Installation')**
        * **[Import](#import 'Import')**
        * **[Usage](#usage 'Usage')**
    * **[Examples](#examples 'Examples')**

<h2 id='short-instruction'>Short instruction</h2>

<h3 id='installation'>Installation</h3>

To install plugin, use command:

```
npm i -D whiteGloom/webpack-loader
```

**[↑ To navigation](#navigation '↑ To navigation')** 

***

<h3 id='import'>Import</h3>

**CommonJS:**

```
var WebpackLoader = require('webpack-loader').default;
```

**ES6+:**

```
import WebpackLoader from 'webpack-loader';
```

**[↑ To navigation](#navigation '↑ To navigation')** 

***

<h3 id='usage'>Usage</h3>

To create an instance of plugin, use commands:

```
new WebpackLoader();
```

**[↑ To navigation](#navigation '↑ To navigation')** 

***

<h2 id='examples'>Examples</h2>

```js
import WebpackLoader from 'webpack-loader';

const workspace = process.cwd();
const wl = new WebpackLoader();

wl.makeNewConfig({
  id: 'major',
  configData: {
    configs: {
      entry: `${workspace}/index.js`,
      output: {
        filename: 'production.js',
        path: `${workspace}/dist/`
      }    
    }
  }
});

wl.makeNewConfig({
  id: 'minor',
  configData: {
    configs: [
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
    ]
  }
});

wl.start({
  configs: ['major, minor'],
  serviceConfig: ['devServer']
});
```

**[↑ To navigation](#navigation '↑ To navigation')** 