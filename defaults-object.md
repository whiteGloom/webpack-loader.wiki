<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **Own properties:**
        * **[ids](#ids-prop 'ids')**
        * **[handlers](#handlers-prop 'handlers')**
        * **[presets](#presets-prop 'presets')**
* **Handlers:**
    * **Own handlers:**
        * **[getNativeHandler](#getnativehandler-handler 'getNativeHandler handler')**
* **Methods:**
    * **Own methods:**
        * **[getPreset](#getpreset-method 'getPreset method')**
* **Reserved IDs:**
    * **[watchConfigId](#watchconfigid-id 'watchConfigId')**
    * **[devServerConfigId](#devserverconfigid-id 'devServerConfigId')**
* **Config presets:**
    * **Simple presets:**
        * **[default](#defaults-simple-preset 'default')**
    * **Service presets:**
        * **[default](#defaults-serv-preset 'default')**
        * **[watch](#watch-serv-preset 'watch')**
        * **[devServer](#devserver-serv-preset 'devServer')**

<h1 id='description'>Description</h1>

**Description:** Contains the default IDs, presets for configs, handlers.

**Type:** `object`

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='properties'>Properties</h1>

<h2 id='own-properties'>Own properties</h2>

<h3 id='ids-prop'>ids</h3>

**Description:** Contains reserved IDs<sup>[[§]](#reserved-ids 'Reserved IDs')</sup> for configs.

**Type:** `object`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='handlers-prop'>handlers</h3>

**Description:** Contains handlers for Webpack logs.

**Type:** `object`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='presets-prop'>presets</h3>

**Description:** Contains presets for reserved configs.

**Type:** `object`

**Properties:**

* **[simple](#simple-presets 'Simple presets')** - _type: object._ Contains presets for simple configs.
* **[service](#service-presets 'Service presets')** - _type: object._ Contains presets for service configs.

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='handlers'>Handlers</h1>

<h2 id='own-handler'>Own handlers</h1>

<h3 id='getnativehandler-handler'>getNativeHandler</h3>

**Description:** Handler for native Webpack responses.

**Type:** `function`

**Value:**

```
getNativeHandler(options = {}) {
  const { callback, processName = 'Webpack builder' } = options;
  return (err, stats) => {
    let hasErrors = false;
    let hasWarnings = false;

    if (err) {
      console.error(err.stack || err);
      if (err.details) console.error(err.details);
      hasErrors = true;
    } else {
      const info = stats.toJson();

      if (stats.hasWarnings()) {
        console.warn(info.warnings);
        hasWarnings = true;
      }
      if (stats.hasErrors()) {
        console.error(info.errors);
        hasErrors = true;
      }
    }

    if (!hasErrors) {
      if (hasWarnings) {
        console.log(colors.red.underline(`\n${processName}: compiled with warnings!\n`));
      } else {
        console.log(colors.green.underline(`\n${processName}: compiled successfully.\n`));
      }
      if (typeof callback === 'function') callback(stats, true);
    } else {
      if (hasErrors) console.log(colors.red.underline(`\n${processName}: compilation failed!\n`));
      if (this.watcher) this.watcher = null;
      if (typeof callback === 'function') callback(stats, false);
    }
  };
}
```

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='methods'>Methods</h1>

<h2 id='own-methods'>Own methods</h2>

<h3 id='getpreset-method'>getPreset</h3>

**Description:** Returns preset<sup>[[§]](#config-presets 'Config presets')</sup> for config.

**Usage:**

```
.getPreset(id, isService)
```

**Arguments:**

* **id** - _type: string, default: "default"._ ID of searched config<sup>(see [Config &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class 'Config class'))</sup>.
* **isService** - _type: bool, default: false._ Is searched config service<sup>(see [ServiceConfig &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/ServiceConfig-class 'ServiceConfig class'))</sup>.

**Returns:** preset<sup>[[§]](#config-presets 'Config presets')</sup>.

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='reserved-ids'>Reserved IDs</h1>

<h2 id='devserverconfigid-id'>devServerConfigId</h2>

**Value:** "devServer"

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='watchconfigid-id'>watchConfigId</h2>

**Value:** "watch"

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='config-presets'>Config presets</h1>

<h2 id='simple-presets'>Simple presets</h2>

<h3 id='default-simple-preset'>default</h3>

**Description:** Default preset for configs<sup>(see [Config &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class 'Config class'))</sup>.

**Value:**

```
{
  configDefaults() {
    return {
      mode: 'development',
      entry: {},
      output: {},
      module: {
        rules: []
      },
      plugins: [],
      optimization: {},
      resolve: {}
    };
  }
}
```

**[↑ To navigation](#navigation '↑ To navigation')**

<h2 id='service-presets'>Service presets</h2>

<h3 id='default-serv-preset'>default</h3>

**Description:** Default preset for service configs<sup>(see [ServiceConfig &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/ServiceConfig-class 'ServiceConfig class'))</sup>.

**Value:**

```
{
  startDefaults() {},
  stopDefaults() {}
}
```

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='watch-serv-preset'>watch</h3>

**Description:** Preset for config, that starts Webpack-dev-server<sup>(see [webpack-watch &#10150;](https://webpack.js.org/configuration/watch/ 'webpack-watch'))</sup>

**Value:**

```
{
  startDefaults(configured, options = {}) {
    const { callback } = options;
    this.handler = configured.watch(this.config, defaults.handlers.getNativeHandler({
      processName: defaults.ids.watchConfigId,
      callback
    }));
  },
  stopDefaults(options = {}) {
    let { callback } = options;
    if (typeof callback !== 'function') callback = () => {};
    this.handler.close(callback);
    console.log(colors.yellow.underline(`\n${defaults.watchConfigId}: compilation was stopped.\n`));
    this.handler = null;
  }
}
```

**Uses:**

* **[nativeHandler](#getnativehandler-handler 'getNativeHandler method')**

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='devserver-serv-preset'>devServer</h3>

**Description:** Preset for config, that starts Webpack-dev-server<sup>(see [webpack-dev-server &#10150;](https://webpack.js.org/configuration/dev-server/ 'webpack-dev-server'))</sup>

**Value:**

```
{
  startDefaults(configured, options = {}) {
    const { port = 8080, callback } = options;
    function devServerHandler(err) {
      if (!err) {
        console.log(colors.green.underline(`\nDevServer: opened on http://localhost:${port}\n`));
      } else {
        console.error(err);
        console.log(colors.red.underline('\nDevServer: can not be opened!\n'));
      }
      if (typeof callback === 'function') callback(err);
    }
    this.handler = new WebpackDevServer(configured, this.config);
    this.handler.listen(port, '127.0.0.1', devServerHandler);
  },
  stopDefaults(options = {}) {
    let { callback } = options;
    if (typeof callback !== 'function') callback = () => {};
    this.handler.close(callback);
    console.log(colors.yellow.underline(`\n${defaults.devServerConfigId}: compilation was stopped.\n`));
    this.handler = null;
  }
}
```

**[↑ To navigation](#navigation '↑ To navigation')**