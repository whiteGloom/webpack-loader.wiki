<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **[config](#config 'config')**
* **Methods:**
    * **[addToConfig](#addtoconfig 'addToConfig')**
    * **[setConfigDefaults](#setconfigdefaults 'setConfigDefaults')**
    * **[resetConfig](#resetconfig 'resetConfig')**
    * **[resetToDefaults](#resettodefaults 'resetToDefaults')**

<h1 id='description'>Description</h1>

Class that contains a simple webpack config.

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h1 id='properties'>Properties</h1>

<h2 id='config'>config</h2>

Contains a simple Webpack config.

**Type:** _object._

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h1 id='methods '>Methods</h1>

<h2 id='addToConfig'>addToConfig</h2>

Merging passed configs into the `config`<sup>(see [config](#config 'config'))</sup> property.

```
.addToConfig(configs)
```

_Arguments:_
* **configs** - _type: \[object] || object._

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='setconfigdefaults'>setConfigDefaults</h2>

Set the function, that returns default state of the `config`<sup>(see [config](#config 'config'))</sup> property.

```
.setConfigDefaults(func)
```

_Arguments:_
* **func** - _type: function._

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='resetconfig'>resetConfig</h2>

Resets the `config`<sup>(see [config](#config 'config'))</sup> property to its default state<sup>(see [setConfigDefaults](#setconfigdefaults 'setConfigDefaults'))</sup>.

```
.resetConfig()
```

**[↑ To navigation](#navigation '↑ To navigation')**

***

<h2 id='resettodefaults'>resetToDefaults</h2>

Calls the functions that reset properties and methods.

```
.resetToDefaults()
```

_Calls:_
* **resetConfig** <sup>(see [resetConfig](#resetconfig 'resetConfig'))</sup>

**[↑ To navigation](#navigation '↑ To navigation')**