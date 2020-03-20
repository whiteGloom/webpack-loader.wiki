<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **[Parent properties &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#methods 'Parents properties')**
    * **[handler](#handler-prop 'handler')**
    * **[startDefaults](#startdefaults-prop 'startDefaults')**
    * **[stopDefaults](#stopdefaults-prop 'stopDefaults')**
* **Methods:**
    * **[Parent methods &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#properties 'Parent methods')**
    * **Extended methods:**
        * **[resetToDefaults](#resettodefaults-method 'resetToDefaults')**
    * **Own methods:**
        * **[setStartFunction](#setstartfunction-method 'resetStopFunction')**
        * **[setStopFunction](#setstopfunction-method  'resetStopFunction')**
        * **[setStartDefaults](#setstartdefaults-method 'resetStopFunction')**
        * **[setStopDefaults](#setstopdefaults-method 'resetStopFunction')**
        * **[start](#start-method 'start')**
        * **[stop](#stop-method 'stop')**
        * **[resetStartFunction](#resetstartfunction-method 'resetStopFunction')**
        * **[resetStopFunction](#resetstopfunction-method 'resetStopFunction')**

<h1 id='description'>Description</h1>

**Extends: `Config` class<sup>(see [Config &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class 'Config  class'))</sup>.**

Class that contains service configs, for example, config for Webpack's `Watch`<sup>(see [Watch &#10150;](https://webpack.js.org/configuration/watch/#watch 'Webpack Watch mode'))</sup> mode.

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='properties'>Properties</h1>

<h2 id='handler-prop'>handler</h2>

Contains handler (`Watching`, for example <sup>(see [Watching &#10150;](https://webpack.js.org/api/node/#watching 'Watching instance'))</sup>) provided by `start`<sup>(see [start](#start 'start method'))</sup> method.

_May be changed by:_

* **[start](#start-method 'start method')**
* **[stop](#stop-method 'stop method')**

**Default:** `null`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='startdefaults-prop'>startDefaults</h2>

Contains function that uses as default version of `stop` method <sup>(see [start](#start-method 'start method'))</sup>.

_May be changed by:_

* **[setStartDefaults](#setstartdefaults-method 'setStartDefaults method')**

**Default:** `() => {}`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='stopdefaults-prop'>stopDefaults</h2>

Contains function that uses as default version of `stop` method <sup>(see [stop](#stop-method 'stop method'))</sup>.

_May be changed by:_

* **[setStopDefaults](#setstopdefaults-method 'setStopDefaults method')**

**Default:** `() => {}`

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='methods'>Methods</h1>

<h2 id='parent-methods'><a href='https://github.com/whiteGloom/webpack-loader/wiki/Config-class#properties' title='Parent methods'>Parent methods &#10150;</a></h2>

<h2 id='extended-methods'>Extended methods</h2>

<h3 id='resettodefaults-method'>resetToDefaults</h3>

Calls the functions that reset properties and methods.

```
.resetToDefaults()
```

**Extends:** super.[resetToDefaults() &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#resettodefaults 'resetToDefaults parent method')

_Calls:_
* **[resetStartFunction](#resetstartfunction-method 'resetStartFunction method')**
* **[resetStopFunction](#resetstopfunction-method 'resetStopFunction method')**

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='own-methods'>Own methods</h2>

<h3 id='setstartfunction-method'>setStartFunction</h3>

Sets the `start` function <sup>(see [start](#start-method 'start method'))</sup>.

```
.setStartFunction(func)
```

_Arguments:_

* **func** - _type: function._

**Note:** Passed function will be binded to this class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setstopfunction-method'>setStopFunction</h3>

Sets the `stop` function <sup>(see [stop](#stop-method 'stop method'))</sup>.

```
.setStopFunction(func)
```

_Arguments:_

* **func** - _type: function._

**Note:** Passed function will be binded to this class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setstartdefaults-method'>setStartDefaults</h3>

Sets the default version of `start` function <sup>(see [start](#start-method 'start method'))</sup>.

```
.setStartDefaults(func)
```

_Arguments:_

* **func** - _type: function._

**Note:** Passed function will be binded to this class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setstopdefaults-method'>setStopDefaults</h3>

Sets the default version of `stop` function <sup>(see [stop](#stop-method 'stop method'))</sup>.

```
.setStopDefaults(func)
```

_Arguments:_

* **func** - _type: function._

**Note:** Passed function will be binded to this class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='start-method'>start</h3>

Runs the `start` function.

```
.start(...)
```

**Arguments:** arguments of `start` function.

_May be changed by:_
 * **[setStopFunction](#setstopfunction-method 'setStopFunction method')**
 * **[resetStopFunction](#resetstopfunction-method 'resetStopFunction method')**

**Default:** function stored in `startDefaults` property <sup>(see [startDefaults](#startdefaults-prop 'startDefaults property'))</sup>.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='stop-method'>start</h3>

Runs the `stop` function.

```
.stop(...)
```

**Arguments:** arguments of `stop` function.

_May be changed by:_
 * **[setStopFunction](#setstopfunction-method 'setStopFunction method')**
 * **[resetStopFunction](#resetstopfunction-method 'resetStopFunction method')**

**Default:** function stored in `startDefaults` property <sup>(see [startDefaults](#startdefaults-prop 'startDefaults property'))</sup>.

**[↑ To navigation](#navigation '↑ To navigation')**