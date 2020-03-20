<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **[config](#config-prop 'config')**
* **Methods:**
    * **Own methods:**
        * **[addToConfig](#addtoconfig-method 'addToConfig')**
        * **[setConfigDefaults](#setconfigdefaults-method 'setConfigDefaults')**
        * **[getConfigDefaults](#getconfigdefaults-method 'getConfigDefaults')**
        * **[resetConfig](#resetconfig-method 'resetConfig')**
        * **[resetToDefaults](#resettodefaults-method 'resetToDefaults')**

<h1 id='description'>Description</h1>

Class that contains a simple webpack config.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h1 id='properties'>Properties</h1>

<h2 id='config-prop'>config</h2>

Contains a simple Webpack config.

_May be changed by:_

* **[resetConfig](#resetconfig-method 'resetConfig')**
* **[addToConfig](#addtoconfig-method 'addToConfig')**

**Type:** `object`

**Default:** `null`

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h1 id='methods '>Methods</h1>

<h2 id='own-methods'>Own methods</h2>

<h3 id='addToConfig-method'>addToConfig</h2>

Merging passed configs into the `config` property <sup>(see [config](#config-prop 'config property'))</sup>.

```
.addToConfig(configs)
```

_Arguments:_
* **configs** - _type: \[object] || object._

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='setconfigdefaults-method'>setConfigDefaults</h2>

Set the `getConfigDefaults` method <sup>(see [getConfigDefaults](#getconfigdefaults-method 'getConfigDefaults method'))</sup>.

```
.setConfigDefaults(func)
```

_Arguments:_
* **func** - _type: function._

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='getconfigdefaults-method'>getConfigDefaults</h2>

Returns default state for `config` property <sup>(see [config](#config-prop 'config property'))</sup>.

May be changed by `setConfigDefaults` method <sup>(see [setConfigDefaults](#setconfigdefaults-method 'setConfigDefaults method'))</sup>.

**Default:** `() => ({})`

***

<h3 id='resetconfig-method'>resetConfig</h2>

Resets the `config`<sup>(see [config](#config-prop 'config property'))</sup> property to its default state<sup>(see [setConfigDefaults](#setconfigdefaults 'setConfigDefaults method'))</sup>.

```
.resetConfig()
```

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h3 id='resettodefaults-method'>resetToDefaults</h2>

Calls the functions that reset properties and methods.

```
.resetToDefaults()
```

_Calls:_
* **resetConfig** <sup>(see [resetConfig](#resetconfig-method 'resetConfig method'))</sup>

**[↑ To navigation](#navigation '↑ To navigation')**