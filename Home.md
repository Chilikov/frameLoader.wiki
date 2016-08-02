# FrameLoader
Библиотека для подключения, загрузки и управления `iframe`. Для управления `iframe` страница использует `frameLoader.js` на стороне целевой страницы и `frameListener.js` на стороне подключаемого `iframe`.

### frameLoader.js
Модуль для непосредственного управления `iframe`. Подключается на целевой странице. Инициализация:
<pre lang="javascript">
fl = new FrameLoader({
    url: 'frame.html',
    el: '#frameContainer',
    // other options
});
</pre>

Параметры инициализации:

`url` (String) абсолютный или относительный путь к фрейму URL.

`el` (String|HTMLElement) селектор или HTMLElement в который будет помещен фрейм, загруженный из `url`.

`onLoad` (function) будет вызвана при успешной загрузке фрейма на страницу.

`onMessage(data)` (function) будет вызвана при получении сообщения от фрейма. `data` (object) тело сообщения.

`id` (String) не обязательный идентификатор фрейма. Используется для общения `frameLoader.js` и 
`frameListener.js`. Должен быть уникальным для каждого подключенного фрейма. По умолчанию генерируется на основании `url`.

Экземпляр FrameLoader (`fl`) имеет <a href="http://backbonejs.ru/#Events" target="_blank">EventEmitter</a>  и генерирует события `message`, `message:[type]` и `load` соответственно. Подписка на эти события аналогична <a href="http://backbonejs.ru/#Events" target="_blank">Backbone.Events</a>.
<pre lang="javascript">
fl.on('message', function (data) {
// событие срабатывает каждый раз когда фрейм присылает сообщение 
} );

fl.on('message:typeName', function (data) {
// событие срабатывает только для сообщений с типом typeName
// при этом событие `message` тоже будет запущено
} );

fl.on('load', function () {
// событие срабатывает при загрузке фрейма
} );
</pre>

API:

`send(data)` (function) отправка данных фрейму. `data` (object) данные.
<pre lang="javascript">
// обычное сообщение
fl.send({message: 'Text message'});

// сообщение с типом
fl.send({message: 'Text message', type: 'typeName'});
</pre>

`hide` (function) скрыть элемент iframe.

`show` (function) показать элемент iframe.

### frameListener.js
Модуль для связи `iframe` с целевой страницей. Подключается внутри `iframe`. Инициализация:
<pre lang="javascript">
fl = new FrameListener();
</pre>

Параметры инициализации:

`onLoad` (function) будет вызвана при успешной установкой связи с целевой страницы (сообщение от `frameLoader.js`).

`onMessage(data, event)` (function) будет вызвана при получении сообщения от целевой страницы. `data` (object) тело сообщения. `event` postMessage native event.

API:

`send(data)` (function) отправка данных целевой странице. `data` (object) данные.

`style(cssProperties)` (function) отправка стилей корневому элементу `iframe`. `cssProperties` (object) CSS стили, которые будут установлены в `HTMLElement.style`.

<a href="https://github.com/Chilikov/frameLoader/tree/master/example/basic">Пример использования простого подключения фрейма.</a>

<a href="https://github.com/Chilikov/frameLoader/wiki/Product-API">Пример создания javascript API для своего продукта, который подключается через фрейм.</a>