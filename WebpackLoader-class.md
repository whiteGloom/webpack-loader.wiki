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
        * **[getSimpleConfigModel](#getSimpleConfigModel-method 'getSimpleConfigModel method')**
        * **[getServiceConfigModel](#getServiceConfigModel-method 'getServiceConfigModel method')**

<h1>Description</h1>

**Description:** The main part of plugin. Contains configs and logic to work with them.

**Type:** `class`

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='methods'>Methods</h1>

<h2 id='own-methods'>Own methods</h2>

<h3 id='makeNewConfig-method'>makeNewConfig</h3>

**Description:** Creates new config instance.

**Usage:**

```
.makeNewConfig(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **id** - _type: string._
    * **preset** - _type: object=. Default: see [setPreset method &#10150;](./Defaults-class#setPreset-method 'setPreset method')._
    * **configData** - _type: object=. Default: {}._
    * **isService** - _type: boolean=. Default: false._
* **serviceOptions** - _type: object=. Default: {}._
    * **isForced** - _type: boolean=. Default: false._
    * **isSilent** - _type: boolean=. Default: false._
    
**Notes:**
* If `isForced` is true and config with a such id already exists, then overrides config.
* If `isSilent` is true, then mutes console alerts.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='getConfig-method'>getConfig</h3>

**Description:** Returns config.

**Usage:**

```
.getConfig(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **id** - _type: string._
    * **isService** - _type: boolean=. Default: false._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean=. Default: false._
    
**Notes:**
* If `isSilent` is true, then mutes console alerts.

**Returns:** [Config](./Config-class 'Config class') or [ServiceConfig](./ServiceConfig-class 'ServiceConfig class') class instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='getConfigs-method'>getConfigs</h3>

**Description:** Returns branch with service/simple configs.

**Usage:**

```
.getConfigs(options)
```

**Arguments:**

* **options** - _type: object._
    * **isService** - _type: boolean=. Default: false._
    
**Returns:** object.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='removeConfig-method'>removeConfig</h3>

**Description:** Removes config.

**Usage:**

```
.removeConfig(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **id** - _type: string._
    * **isService** - _type: boolean=. Default: false._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean=. Default: false._
    
**Notes:**
* Stops service config before removing.
* If `isSilent` is true, then mutes console alerts.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='removeConfigs-method'>removeConfigs</h3>

**Description:** Removes all config.

**Usage:**

```
.removeConfigs()
```
    
**Notes:**
* Stops service configs before removing.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='start-method'>start</h3>

**Description:** Starts webpack build.

**Usage:**

```
.start(options)
```

**Arguments:**
* **options** - _type: object._
    * **configs** - _type: object= || string= || Config= || [ ...(object || string || Config) ]=. Defaults: see notes._
    * **serviceConfigs** - _type: string= || ServiceConfig= || [ ...(string || ServiceConfig) ]=. Defaults: see notes._
    * **startOptions** - _type: any._
    
**Notes:**
* If no `serviceConfigs` passed, then run simple Webpack's building.
* If no `configs` passed, then build all configs.
* Runs [start method](./ServiceConfig-class#start-method 'start method') with arguments: (prepared Webpack instance with configs <sup>(see [webpack()](https://webpack.js.org/api/node/#webpack 'webpack() node method'))</sup>, `startOptions`). 

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='stop-method'>stop</h3>

**Description:** Stops Webpack's building.

**Usage:**

```
.stop(options)
```

**Arguments:**
* **options** - _type: object._
    * **stopOptions** - _type: any._
    
**Notes:**
* Runs [stop method](./ServiceConfig-class#stop-method 'start method') with arguments: (`stopOptions`). 

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='getDefaults-method'>getDefaults</h3>

**Description:** Returns defaults.

**Usage:**

```
.getDefaults()
``` 

**Returns:** [Defaults class](./Defaults-class 'Defaults class') instance.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='getSimpleConfigModel-method'>getSimpleConfigModel</h3>

**Description:** Returns simple config class.

**Usage:**

```
.getSimpleConfigModel()
```

**Returns:** [Config](./Config-class 'Config class') class.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='getServiceConfigModel-method'>getServiceConfigModel</h3>

**Description:** Returns simple config class.

**Usage:**

```
.getServiceConfigModel()
```

**Returns:** [ServiceConfig](./ServiceConfig-class 'ServiceConfig class') class.

**[↑ To navigation](#navigation '↑ To navigation')**