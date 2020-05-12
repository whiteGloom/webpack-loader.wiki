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
        * **[resetToDefaults](#resettodefaults-method 'resetToDefaults method')**
    * **Own methods:**
        * **[setStartFunction](#setstartfunction-method 'resetStopFunction method')**
        * **[setStopFunction](#setstopfunction-method  'resetStopFunction method')**
        * **[setStartDefaults](#setstartdefaults-method 'resetStopFunction method')**
        * **[setStopDefaults](#setstopdefaults-method 'resetStopFunction method')**
        * **[start](#start-method 'start method')**
        * **[stop](#stop-method 'stop method')**
        * **[resetStartFunction](#resetstartfunction-method 'resetStopFunction method')**
        * **[resetStopFunction](#resetstopfunction-method 'resetStopFunction method')**

<h1 id='description'>Description</h1>

**Description:** Class contains service configs, for example, config for Webpack's [Watch &#10150;](https://webpack.js.org/configuration/watch/#watch 'Webpack Watch mode') mode.

**Type:** `class`

**Extends: `Config`<sup>[[&#10150;]](./Config-class 'Config  class')</sup> class.**

**[↑ To navigation](#navigation '↑ To navigation')**


<h1 id='properties'>Properties</h1>

<h2 id='parent-properties'><a href='/Config-class#properties' title='Parent properties'>Parent properties &#10150;</a></h2>

<h2 id='own-properties'>Own properties</h2>

<h3 id='handler-prop'>handler</h3>

**Description:** Contains handler ([Watching &#10150;](https://webpack.js.org/api/node/#watching 'Watching instance'), for example) provided by `start`<sup>[[§]](#start 'start method')</sup> method.

**Default:** `null`

***

<h3 id='isrunning-prop'>isRunning</h3>

**Description:** Indicates that configs state.

**Type:** `boolean`

**Default:** `false`

**[↑ To navigation](#navigation '↑ To navigation')**


<h1 id='methods'>Methods</h1>

<h2 id='parent-methods'><a href='/Config-class#methods' title='Parent methods'>Parent methods &#10150;</a></h2>

<h2 id='extended-methods'>Extended methods</h2>

<h3 id='resettodefaults-method'>resetToDefaults</h3>

**Description:** Calls the functions that reset properties and methods.

**Usage:**

```
.resetToDefaults()
```

**Extends:** super.[resetToDefaults() &#10150;](./Config-class#resettodefaults 'resetToDefaults parent method')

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
.setStartFunction(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **startFunction** - _type: function._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean=. Default: false._

**Note:** Passed function will be binded to class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setstopfunction-method'>setStopFunction</h3>

**Description:** Sets the `stop`<sup>[[§]](#stop-method 'stop method')</sup> function.

**Usage:**

```
.setStopFunction(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **stopFunction** - _type: function._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean=. Default: false._

**Note:** Passed function will be binded to class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setstartdefaults-method'>setStartDefaults</h3>

**Description:** Sets the default version of `start`<sup>[[§]](#start-method 'start method')</sup> function.

**Usage:**

```
.setStartDefaults(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **startDefaults** - _type: function._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean. Default: false._

**Note:** Passed function will be binded to class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setstopdefaults-method'>setStopDefaults</h3>

**Description:** Sets the default version of `stop`<sup>[[§]](#stop-method 'stop method')</sup> function.

**Usage:**

```
.setStopDefaults(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **stopDefaults** - _type: function._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean. Default: false._

**Note:** Passed function will be binded to class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='start-method'>start</h3>

**Description:** Uses in WebpackLoader.[start&#10150;](./WebpackLoader-class#start-method 'start method') method.

**May be changed directly by:**

 * **[setStartFunction](#setstartfunction-method 'setStartFunction method')**

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='stop-method'>stop</h3>

**Description:** Uses in WebpackLoader.[stop&#10150;](./WebpackLoader-class#stop-method 'stop method') method.

**May be changed directly by:**

 * **[setStopFunction](#setstopfunction-method 'setStopFunction method')**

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