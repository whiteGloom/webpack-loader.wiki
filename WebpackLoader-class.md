<h1>The page is in process.</h1>

***

***

<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Methods:**
    * **Own methods:**
        * **[makeNewConfig](#makeNewConfig-method 'makeNewConfig method')**
        * **[getConfig](#getConfig-method 'getConfig method')**
        * **[getConfigs](#getConfigs-method 'getConfigs method')**
        * **[removeConfig](#removeConfig-method 'removeConfig method')**
        * **[removeConfigs](#removeConfigs-method 'removeConfigs method')**
        * **[start](#start-method 'start method')**
        * **[stop](#stop-method 'stop method')**
        * **[getDefaults](#getDefaults-method 'getDefaults method')**
        * **[getModel](#getModel-method 'getModel method')**

<h1>Description</h1>

**Description:** The main part of plugin. Contains configs and logic to work with them.

**Type:** `class`

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='methods'>Methods</h1>

<h2 id='own-methods'>Own methods</h2>

<h3 id='makenewconfig-method'>makeNewConfig</h3>

**Description:** Creates new config instance.

**Usage:**

```
.makeNewConfig(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **id** - _type: string._
    * **configData** - _type: object=. Default: {}._
    * **preset** - _type: object=. Default: see [setPreset method &#10150;](./Defaults-class#setPreset-method 'setPreset method')._
    * **isService** - _type: boolean=. Default: false._
* **serviceOptions** - _type: object=. Default: {}._
    * **isForced** - _type: boolean=. Default: false._
    * **isSilent** - _type: boolean=. Default: false._

**[↑ To navigation](#navigation '↑ To navigation')**