<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Methods:**
    * **Own methods:**
        * **[setHandler](#setHandler-method 'setHandler method')**
        * **[getHandler](#getHandler-method 'getHandler method')**
        * **[setPreset](#setPreset-method 'setPreset method')**
        * **[getPreset](#getPreset-method 'getPreset method')**

<h1 id='description'>Description</h1>

**Description:** Contains presets for configs and other reusable stuff.

**Type:** `class`

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='methods'>Methods</h1>

<h2 id='own-methods'>Own methods</h2>

<h3 id='setHandler-method'>setHandler</h3>

**Description:** Setts a handler that may be used for handling webpack logs etc.

**Usage:**

```
.setHandler(options)
```

**Arguments:**
* **options** - _type: object._
    * **id** - _type: string=._
    * **handler** - _type: function._
    * **isDefault** - _type: boolean. Default: !id._

**Notes:**
* If no id passed, handler will be used as default.  

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='getHandler-method'>getHandler</h3>

**Description:** Returns handler.

**Usage:**

```
.getHandler(options)
```

**Arguments:**
* **options** - _type: object._
    * **id** - _type: string=._
    
**Notes:**
* If no id passed, returns default handler.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setPreset-method'>setPreset</h3>

**Description:** Sets preset for a config.

**Usage:**

```
.setPreset(options)
```

**Arguments:**
* **options** - _type: object._
    * **id** - _type: string=._
    * **preset** - _type: object._
    * **isService** - _type: boolean=. Default: false._
    * **isDefault** - _type: boolean=. Default: !id._
    
**Notes:**
* If no id passed, preset will be used as default.
* [makeNewConfig method](./WebpackLoader-class#makenewconfig-method 'makeNewConfig method') will find preset by a passed id automatically.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='getPreset-method'>getPreset</h3>

**Description:** Returns a preset.

**Usage:**

```
.getPreset(options)
```

**Arguments:**
* **options** - _type: object._
    * **id** - _type: string=._
    * **isService** - _type: boolean=. Default: false._
    
**Notes:**

* If no id passed, preset returns default config.

**[↑ To navigation](#navigation '↑ To navigation')**