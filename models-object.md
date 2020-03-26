<h1 id='navigation'>Navigation</h1>

* **[Description](#description 'Description')**
* **Properties:**
    * **[models](#models-prop 'models property')**
* **Methods:**
    * **[getModel](#getmodel-method 'getModel method')**

<h1 id='description'>Description</h1>

**Description:** Contains models of configs.

**Type:** `object`

<h1 id='properties'>Properties</h1>

<h2 id='models-prop'>models</h2>

**Description:** Contains models of configs.

**Type:** `object`

**Properties:**

* **keyName:** `simple`, **value:** [simpleConfig &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/Config-class 'Config class')
* **keyName:** `service`, **value:** [serviceConfig &#10150;](https://github.com/whiteGloom/webpack-loader/wiki/ServiceConfig-class 'serviceConfig class')

**[↑ To navigation](#navigation '↑ To navigation')**

<h1 id='methods'>Methods</h1>

<h2 id='getmodel-method'>getModel</h2>

**Description:** Returns model of config.

**Usage:**

```
.getModel(isService)
```

**Arguments:**

* **isService** - _type: bool._ Is searched config service.

**Returns:** Class<sup>[[§]](#models-prop 'models property')</sup> of config.

**[↑ To navigation](#navigation '↑ To navigation')**