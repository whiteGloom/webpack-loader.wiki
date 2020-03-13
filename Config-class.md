<h2 id='свойства'>Свойства</h2>

<h3 id='config'>config</h3>

Свойство содержит обычный Webpack конфиг.

**Type:** _object_

<h2 id='методы'>Методы</h2>

<h3 id='addToConfig'>addToConfig</h3>

Сливает переданные конфиги с свойством `config` <sup>(см. [config](#config 'config'))</sup>.

```
.addToConfig(configs)
```

_Arguments:_
* **configs** - _type: \[object] || object._ Конфиги для слияния.

***

<h3 id='setconfigdefaults'>setConfigDefaults</h3>

Заменяет функцию, возвращающую стандартное состояние для свойства `config`<sup>(см. [config](#config 'config'))</sup>.

```
.setConfigDefaults(func)
```

_Arguments:_
* **func** - _type: function._ Функция, возвращающая стандартное состояние.

***

<h3 id='resetconfig'>resetConfig</h3>

Функция, сбрасывающая свойство `config`<sup>(см. [config](#config 'config'))</sup> в стандартное состояние <sup>(см. [setConfigDefaults](#setconfigdefaults 'setConfigDefaults'))</sup>.

```
.resetConfig()
```

***

<h3 id='resettodefaults'>resetToDefaults</h3>

Вызывает функции, сбрасывающие свойства в стандартное состояние.

```
.resetToDefaults()
```

_Calls:_
* **resetConfig** <sup>(см. [resetConfig](#resetconfig 'resetConfig'))</sup>