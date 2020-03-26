<h1>The page is in process.</h1>

***

***

<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **Own properties:**
        * **[defaults &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/defaults-object 'defaults object')**
        * **[models &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/models-object 'models object')**
        * **[configs](#configs-prop 'configs')**
* **Methods:**
    * **Own methods:**
        * **[makeNewConfig](#makenewconfig-method 'makeNewConfig')**
        * **[addToConfig](#addtoconfig-method 'addToConfig')**
        * **[getConfig](#getconfig-method 'getConfig')**
        * **[getConfigs](#getconfigs-method 'getConfigs')**
        * **[resetConfig](#resetconfig-method 'resetConfig')**
        * **[removeConfig](#removeconfig-method 'removeConfig')**
        * **[removeAllConfigs](#removeallconfigs-method 'removeAllConfigs')**
        * **[start](#start-method 'start')**
        * **[stop](#stop-method 'stop')**

<h1>Description</h1>

**Description:** The main part of plugin. Contains configs and logic to work with them.

**Type:** `class`

<h1 id='properties'>Properties</h1>

<h2 id='own-properties'>Own properties</h2>

<h3 id='defaults-prop'><a href='https://github.com/whiteGloom/webpack-loader/wiki/defaults-object' title='defaults object'>defaults &#10150;</a></h3>

***

<h3 id='models-prop'><a href='https://github.com/whiteGloom/webpack-loader/wiki/models-object' title='models object'>models &#10150;</a></h3>

***

<h3 id='configs-prop'>configs</h3>

**Description:** Contains configs, created by makeNewConfig<sup>[[§]](#makenewconfig-method 'makeNewConfig method')</sup> method. 

**Type:** `object`

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='methods'>Methods</h1>

<h2 id='own-methods'>Own methods</h2>

<h3 id='makenewconfig-method'>makeNewConfig</h3>

**Description:** Creates new config instance.

**Usage:**

```
.makeNewConfig(id, options, serviceOptions)
```

**Arguments:**

* **id** - _type: string._ ID of created config.
* **options** - _type: object._ Options that will be passed into config constructor.
* **serviceOptions** - _type: \[string] || object._
    * **isForced** - _type: bool._
    * **isSilent** - _type: bool._
    * **isService** - _type: bool._

**[↑ To navigation](#navigation '↑ To navigation')**