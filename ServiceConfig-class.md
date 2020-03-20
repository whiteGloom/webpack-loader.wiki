<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **[Parent properties &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#methods 'Parents properties')**
    * **[handler](#handler 'handler')**
    * **[startDefaults](#startdefaults 'startDefaults')**
    * **[stopDefaults](#stopdefaults 'stopDefaults')**
* **Methods:**
    * **[Parent methods &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#properties 'Parent methods')**
    * **Extended methods:**
        * **[resetToDefaults](#resettodefaults 'resetToDefaults')**
    * **Own methods:**
        * **[setStartFunction](#setstartfunction 'resetStopFunction')**
        * **[setStopFunction](#setstopfunction  'resetStopFunction')**
        * **[setStartDefaults](#setstartdefaults 'resetStopFunction')**
        * **[setStopDefaults](#setstopdefaults 'resetStopFunction')**
        * **[start](#start 'start')**
        * **[stop](#stop 'stop')**
        * **[resetStartFunction](#resetstartfunction 'resetStopFunction')**
        * **[resetStopFunction](#resetstopfunction 'resetStopFunction')**

<h1 id='description'>Description</h1>

**Extends: `Config` class<sup>(see [Config &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class 'Config  class'))</sup>.**

Class that contains service configs, for example, config for Webpack's `Watch`<sup>(see [Watch &#10150;](https://webpack.js.org/configuration/watch/#watch 'Webpack Watch mode'))</sup> mode.

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='properties'>Properties</h1>

<h2 id='handler'>handler</h2>

Contains handler (`Watching`, for example <sup>(see [Watching &#10150;](https://webpack.js.org/api/node/#watching 'Watching instance'))</sup>) provided by `start`<sup>(see [start](#start 'start method'))</sup> method.

**Default:** `null`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='startdefaults'>startDefaults</h2>

Contains function that uses as default version of `stop` method <sup>(see [start](#start 'start method'))</sup>.

May be changed by `setStartDefaults` method <sup>(see [setStartDefaults](#setstartdefaults 'setStartDefaults method'))</sup>.

**Default:** `() => {}`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='stopdefaults'>stopDefaults</h2>

Contains function that uses as default version of `stop` method <sup>(see [stop](#stop 'stop method'))</sup>.

May be changed by `setStopDefaults` method <sup>(see [setStopDefaults](#setstopdefaults 'setStopDefaults method'))</sup>.

**Default:** `() => {}`

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='methods'>Methods</h1>

<h2 id='parent-methods'><a href='https://github.com/whiteGloom/webpack-loader/wiki/Config-class#properties' title='Parent methods'>Parent methods &#10150;</a></h2>

<h2 id='extended-methods'>Extended methods</h2>

<h3 id='resettodefaults-method'>resetToDefaults</h3>

Calls the functions that reset properties and methods.

**Extends:** super.resetToDefaults() <sup>(see [resetToDefaults &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#resettodefaults 'resetToDefaults parent method'))</sup>

```
.resetToDefaults()
```

_Calls:_
* **resetStartFunction** <sup>(see [resetStartFunction](#resetstartfunction 'resetStartFunction method'))</sup>
* **resetStopFunction** <sup>(see [resetStopFunction](#resetstopfunction 'resetStopFunction method'))</sup>

**[↑ To navigation](#navigation '↑ To navigation')**

***