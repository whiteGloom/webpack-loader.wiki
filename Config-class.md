<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **Own properties:**
        * **[config](#config-prop 'config property')**
* **Methods:**
    * **Own methods:**
        * **[addToConfig](#addToConfig-method 'addToConfig method')**
        * **[setConfigDefaultsGetter](#setConfigDefaultsGetter-method 'setConfigDefaultsGetter method')**
        * **[resetConfig](#resetConfig-method 'resetConfig method')**
        * **[resetToDefaults](#resetToDefaults-method 'resetToDefaults method')**

<h1 id='description'>Description</h1>

**Description:** Class contains a simple webpack config.

**Type:** `class`

**Arguments:**
* **options** - _type: object=. Default: {}._
    * **configDefaultsGetter** - _type: function=._
    * **configs** - _type: object config= || [object config]=._

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h1 id='properties'>Properties</h1>

<h2 id='own-properties'>Own properties</h2>

<h3 id='config-prop'>config</h3>

**Description:** Contains a simple Webpack config.

**Type:** `object`

**Default:** `null`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h1 id='methods '>Methods</h1>

<h2 id='own-methods'>Own methods</h2>

<h3 id='addToConfig-method'>addToConfig</h2>

**Description:** Merging passed configs into the [config property](#config-prop 'config property').

**Usage:**

```
.addToConfig(options, serviceOptions)
```

**Arguments:**

* **options** - _type: object._
    * **configs** - _type: object[] || object._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean=. Default: false._

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setConfigDefaultsGetter-method'>setConfigDefaultsGetter</h2>

**Description:** Sets the getter for config defaults.

**Usage:**

```
.setConfigDefaultsGetter(options, serviceOptions)
```

**Arguments:**
* **options** - _type: object._
    * **configDefaultsGetter** - _type: function._
* **serviceOptions** - _type: object=. Default: {}._
    * **isSilent** - _type: boolean=. Default: false._

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='resetConfig-method'>resetConfig</h2>

**Description:** Resets the [config property](#config-prop 'config property') to its default state<sup>(see [setConfigDefaults](#setconfigdefaults 'setConfigDefaults method'))</sup>.

**Usage:**

```
.resetConfig()
```

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='resetToDefaults-method'>resetToDefaults</h2>

**Description:** Calls the functions that reset properties and methods.

**Usage:**

```
.resetToDefaults()
```

**Calls:**

* **[resetConfig](#resetConfig-method 'resetConfig method')**

**[↑ To navigation](#navigation '↑ To navigation')**