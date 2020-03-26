<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **[Parent properties &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#methods 'Parents properties')**
    * **Own properties:**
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

**Description:** Class that contains service configs, for example, config for Webpack's [Watch &#10150;](https://webpack.js.org/configuration/watch/#watch 'Webpack Watch mode') mode.

**Type:** `class`

**Extends: `Config`<sup>[[&#10150;]](https://github.com/whiteGloom/webpack-loader/wiki/Config-class 'Config  class')</sup> class.**

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='properties'>Properties</h1>

<h2 id='parent-properties'><a href='https://github.com/whiteGloom/webpack-loader/wiki/Config-class#properties' title='Parent properties'>Parent properties &#10150;</a></h2>

<h2 id='own-properties'>Own properties</h2>

<h3 id='handler-prop'>handler</h3>

**Description:** Contains handler ([Watching &#10150;](https://webpack.js.org/api/node/#watching 'Watching instance'), for example) provided by `start`<sup>[[§]](#start 'start method')</sup> method.

**May be changed by:**

* **[start](#start-method 'start method')**
* **[stop](#stop-method 'stop method')**

**Default:** `null`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='startdefaults-prop'>startDefaults</h3>

**Description:** Contains function that uses as default version of `stop`<sup>[[§]](#start-method 'start method')</sup> method.

**May be changed by:**

* **[setStartDefaults](#setstartdefaults-method 'setStartDefaults method')**

**Default:** `() => {}`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='stopdefaults-prop'>stopDefaults</h3>

**Description:** Contains function that uses as default version of `stop`<sup>[[§]](#stop-method 'stop method')</sup> method.

**May be changed by:**

* **[setStopDefaults](#setstopdefaults-method 'setStopDefaults method')**

**Default:** `() => {}`

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='methods'>Methods</h1>

<h2 id='parent-methods'><a href='https://github.com/whiteGloom/webpack-loader/wiki/Config-class#methods' title='Parent methods'>Parent methods &#10150;</a></h2>

<h2 id='extended-methods'>Extended methods</h2>

<h3 id='resettodefaults-method'>resetToDefaults</h3>

**Description:** Calls the functions that reset properties and methods.

**Usage:**

```
.resetToDefaults()
```

**Extends:** super.[resetToDefaults() &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class#resettodefaults 'resetToDefaults parent method')

**Calls:**
* **[resetStartFunction](#resetstartfunction-method 'resetStartFunction method')**
* **[resetStopFunction](#resetstopfunction-method 'resetStopFunction method')**

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='own-methods'>Own methods</h2>

<h3 id='setstartfunction-method'>setStartFunction</h3>

**Description:** Sets the `start`<sup>[[§]](#start-method 'start method')</sup> function.

**Usage:**

```
.setStartFunction(func)
```

**Arguments:**

* **func** - _type: function._

**Note:** Passed function will be binded to this class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setstopfunction-method'>setStopFunction</h3>

**Description:** Sets the `stop`<sup>[[§]](#stop-method 'stop method')</sup> function.

**Usage:**

```
.setStopFunction(func)
```

**Arguments:**

* **func** - _type: function._

**Note:** Passed function will be binded to this class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setstartdefaults-method'>setStartDefaults</h3>

**Description:** Sets the default version of `start`<sup>[[§]](#start-method 'start method')</sup> function.

**Usage:**

```
.setStartDefaults(func)
```

**Arguments:**

* **func** - _type: function._

**Note:** Passed function will be binded to this class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setstopdefaults-method'>setStopDefaults</h3>

**Description:** Sets the default version of `stop`<sup>[[§]](#stop-method 'stop method')</sup> function.

**Usage:**

```
.setStopDefaults(func)
```

**Arguments:**

* **func** - _type: function._

**Note:** Passed function will be binded to this class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='start-method'>start</h3>

**Description:** Runs the function.

**Usage:**

```
.start(...)
```

**Arguments:** arguments of this function.

**May be changed by:**
 * **[setStartFunction](#setstartfunction-method 'setStartFunction method')**
 * **[resetStartFunction](#resetstartfunction-method 'resetStartFunction method')**

**Default:** function stored in `startDefaults`<sup>[[§]](#startdefaults-prop 'startDefaults property')</sup> property.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='stop-method'>stop</h3>

**Description:** Runs the function.

**Usage:**

```
.stop(...)
```

**Arguments:** arguments of this function.

**May be changed by:**

 * **[setStopFunction](#setstopfunction-method 'setStopFunction method')**
 * **[resetStopFunction](#resetstopfunction-method 'resetStopFunction method')**

**Default:** function stored in `stopDefaults`<sup>[[§]](#stopdefaults-prop 'stopDefaults property')</sup> property.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='resetstartfunction-method'>resetStartFunction</h3>

**Description:** resets the `start`<sup>[[§]](#start-method 'start method')</sup> function to default state<sup>(see [setStartDefaults](#setstartdefaults-method 'setStartDefaults method'))</sup>.

**Usage:**

```
.resetStartFunction()
```

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='resetstopfunction-method'>resetStopFunction</h3>

**Description:** resets the `stop`<sup>[[§]](#stop-method 'stop method')</sup> function to default state<sup>(see [setStopDefaults](#setstopdefaults-method 'setStopDefaults method'))</sup>.

**Usage:**

```
.resetStartFunction()
```

**[↑ To navigation](#navigation '↑ To navigation')**