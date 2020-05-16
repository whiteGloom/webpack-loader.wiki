<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **[Parent properties &#10150;](./Config-class#methods 'Parents properties')**
    * **Own properties:**
        * **[handler](#handler-prop 'handler property')**
        * **[isRunning](#isrunning-prop 'isRunning property')**
* **Methods:**
    * **[Parent methods &#10150;](./Config-class#properties 'Parent methods')**
    * **Extended methods:**
        * **[resetToDefaults](#resetToDefaults-method 'resetToDefaults method')**
    * **Own methods:**
        * **[setStartFunction](#setStartFunction-method 'resetStopFunction method')**
        * **[setStopFunction](#setStopFunction-method  'resetStopFunction method')**
        * **[setStartDefaults](#setStartDefaults-method 'resetStopFunction method')**
        * **[setStopDefaults](#setStopDefaults-method 'resetStopFunction method')**
        * **[start](#start-method 'start method')**
        * **[stop](#stop-method 'stop method')**
        * **[resetStartFunction](#resetStartFunction-method 'resetStopFunction method')**
        * **[resetStopFunction](#resetStopFunction-method 'resetStopFunction method')**

<h1 id='description'>Description</h1>

**Description:** Class contains service configs, for example, config for Webpack's [Watch &#10150;](https://webpack.js.org/configuration/watch/#watch 'Webpack Watch mode') mode.

**Type:** `class`

**Extends: [Config class &#10150;](./Config-class 'Config  class')**

**Arguments:**
* **options** - _type: object=. Default: {}._
    * **startDefaultsGetter** - _type: function=._
    * **stopDefaultsGetter** - _type: function=._
    * **startFunction** - _type: function=._
    * **stopFunction** - _type: function=._

**[↑ To navigation](#navigation '↑ To navigation')**


<h1 id='properties'>Properties</h1>

<h2 id='parent-properties'><a href='/Config-class#properties' title='Parent properties'>Parent properties &#10150;</a></h2>

<h2 id='own-properties'>Own properties</h2>

<h3 id='handler-prop'>handler</h3>

**Description:** Contains a handler ([Watching &#10150;](https://webpack.js.org/api/node/#watching 'Watching instance'), for example) provided by [start method](#start 'start method').

**Default:** `null`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='isrunning-prop'>isRunning</h3>

**Description:** Indicates that configs state.

**Type:** `boolean`

**Default:** `false`

**[↑ To navigation](#navigation '↑ To navigation')**


<h1 id='methods'>Methods</h1>

<h2 id='parent-methods'><a href='/Config-class#methods' title='Parent methods'>Parent methods &#10150;</a></h2>

<h2 id='extended-methods'>Extended methods</h2>

<h3 id='resetToDefaults-method'>resetToDefaults</h3>

**Description:** Calls the functions that reset properties and methods.

**Usage:**

```
.resetToDefaults()
```

**Extends:** super.[resetToDefaults() method &#10150;](./Config-class#resettodefaults 'resetToDefaults parent method')

**Calls:**
* **[resetStartFunction method](#resetStartFunction-method 'resetStartFunction method')**
* **[resetStopFunction method](#resetStopFunction-method 'resetStopFunction method')**

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='own-methods'>Own methods</h2>

<h3 id='setStartFunction-method'>setStartFunction</h3>

**Description:** Sets the [start method](#start-method 'start method').

**Usage:**

```
.setStartFunction(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **startFunction** - _type: function._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean=. Default: false._

**Notes:**
* Passed function will be binded to class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setStopFunction-method'>setStopFunction</h3>

**Description:** Sets the [stop method](#stop-method 'stop method').

**Usage:**

```
.setStopFunction(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **stopFunction** - _type: function._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean=. Default: false._

**Notes:**
* Passed function will be binded to class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setStartDefaults-method'>setStartDefaults</h3>

**Description:** Sets the default version of [start method](#start-method 'start method').

**Usage:**

```
.setStartDefaults(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **startDefaults** - _type: function._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean. Default: false._

**Notes:**
* Passed function will be binded to class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setStopDefaults-method'>setStopDefaults</h3>

**Description:** Sets the default version of [stop method](#stop-method 'stop method').

**Usage:**

```
.setStopDefaults(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **stopDefaults** - _type: function._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean. Default: false._

**Notes:**
* Passed function will be binded to class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='start-method'>start</h3>

**Description:** Start function of the config.

**May be changed directly by:**
* **[setStartFunction](#setStartFunction-method 'setStartFunction method')**
 
 **Notes:**
* Used in WebpackLoader.[start method &#10150;](./WebpackLoader-class#start-method 'start method').

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='stop-method'>stop</h3>

**Description:** Stop function of the config.

**May be changed directly by:**
* **[setStopFunction](#setStopFunction-method 'setStopFunction method')**
 
**Notes:**
* Used in WebpackLoader.[stop method &#10150;](./WebpackLoader-class#stop-method 'stop method')

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='resetStartFunction-method'>resetStartFunction</h3>

**Description:** resets the [start method](#start-method 'start method') to default state<sup>(see [setStartDefaults](#setStartDefaults-method 'setStartDefaults method'))</sup>.

**Usage:**

```
.resetStartFunction()
```

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='resetStopFunction-method'>resetStopFunction</h3>

**Description:** resets the [stop method](#stop-method 'stop method') to default state<sup>(see [setStopDefaults](#setStopDefaults-method 'setStopDefaults method'))</sup>.

**Usage:**

```
.resetStartFunction()
```

**[↑ To navigation](#navigation '↑ To navigation')**