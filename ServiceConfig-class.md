<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **[Parent properties](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#methods 'Parents properties')**
    * **[handler](#handler 'handler')**
    * **[startDefaults](#startdefaults 'startDefaults')**
    * **[stopDefaults](#stopdefaults 'stopDefaults')**
* **Methods:**
    * **[Parent methods](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#properties 'Super methods')**
    * **Extended methods:**
        * **[resetToDefaults](#resettodefaults 'resetToDefaults')**
    * **[setStartFunction](#setstartfunction 'resetStopFunction')**
    * **[setStopFunction](#setstopfunction  'resetStopFunction')**
    * **[setStartDefaults](#setstartdefaults 'resetStopFunction')**
    * **[setStopDefaults](#setstopdefaults 'resetStopFunction')**
    * **[start](#start 'start')**
    * **[stop](#stop 'stop')**
    * **[resetStartFunction](#resetstartfunction 'resetStopFunction')**
    * **[resetStopFunction](#resetstopfunction 'resetStopFunction')**

<h1 id='description'>Description</h1>

**Extends: `Config` class<sup>(see [Config class](https://github.com/whiteGloom/webpack-loader/wiki/Config-class 'Config  class'))</sup>.**

Class that contains service configs, for example, config for Webpack's `Watch`<sup>(see [Watch](https://webpack.js.org/configuration/watch/#watch 'Webpack Watch mode'))</sup> mode.

<h1 id='properties'>Properties</h1>

<h2 id='handler'>handler</h2>

Contains handler (`watching`, for example <sup>(see [watching](https://webpack.js.org/api/node/#watching 'watching'))</sup>) provided by `start`<sup>(see [start](#start 'start function'))</sup> function.

**Default:** `null`

<h2 id='startdefaults'>startDefaults</h2>

Contains function that uses as default version of `stop` method <sup>(see [start](#start 'start'))</sup>.

May be changed by `setStartDefaults` method <sup>(see [setStartDefaults](#setstartdefaults 'setStartDefaults'))</sup>.

**Default:** `() => {}`

<h2 id='stopdefaults'>stopDefaults</h2>

Contains function that uses as default version of `stop` method <sup>(see [stop](#stop 'stop'))</sup>.

May be changed by `setStopDefaults` method <sup>(see [setStopDefaults](#setstopdefaults 'setStopDefaults'))</sup>.

**Default:** `() => {}`