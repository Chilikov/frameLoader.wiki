# Product API
<a href="https://github.com/Chilikov/frameLoader/tree/master/example/productAPI">Пример javascript API для продукта</a>, который подключается как `iframe`. В примере описан принцип построения АПИ для продукта.

### Целевая страница (<a href="https://github.com/Chilikov/frameLoader/tree/master/example/productAPI/client/index.html">`client/index.html`</a>)
Для подключения АПИ на целевой странице используется код аналогичный подключению любого виджета.
<pre lang="javascript">
window.productAPICallBack = function (ProductAPI) {

    window.product = ProductAPI.init({
        el: '#frameContainer'
    });
};

(function (d, id) {
    var js,
        head = d.querySelector('head'),
        refEl = head.children[(head.children.length - 1)];

    js = d.createElement('script');
    if (id) { js.id = id; }
    js.src = "bundle.js";
    head.insertBefore(js, refEl);
})(document);
</pre>

Где `productAPICallBack` колбэк функция которая будет вызвана после загрузки `bundle.js` и инициализирует API продукта `ProductAPI.init`.

<a href="https://github.com/Chilikov/frameLoader/tree/master/example/productAPI/client/bundle.js">`bundle.js`</a> содержит в себе `eventEmitter.js`, `frameLoader.js`, `productAPI.js`.

### ProductAPI (<a href="https://github.com/Chilikov/frameLoader/tree/master/example/productAPI/client/productAPI.js">client/productAPI.js</a>)
Класс для создания АПИ продукта.
<pre lang="javascript">
var ProductAPI = function (options) {
    options = options || {};
    this.options = options;

    this.frame = new FrameLoader({
        url: '../frame/frame.html',
        el: options.el
    });
};
</pre>

Параметры инициализации `options`:

`el` (selector|HTMLElement) контейнер в который будет помещен `iframe` продукта.

`url` (String) URL `iframe`, может как храниться в `productAPI.js` статически, так и передаваться параметром из `options`.

`ProductAPI.send(data)` (function) метод для отправки `data` (object) фрейму.

`ProductAPI.toHome()` (function) метод для навигации внутри фрейма. Отправляет сообщение фрейму с типом `navigate`, и свойством `to` которое содержит ключевое слово - назначение. Реакция на данное сообщение должна быть пределена во `frame/frame.js`.
<pre lang="javascript">
toHome: function () {
    this.frame.send({
        type: 'navigate',
        to: 'homePage'
    });
}
</pre>

`ProductAPI.init()` (static function) статическая функция для инициализации `ProductAPI`. 
<pre lang="javascript">
ProductAPI.init = function (options) {
    options = options || {};

    return new ProductAPI(options);
};
</pre>

Функционал данного класса должен соответствовать потребностям продукта, он может быть дополнен/изменен под нужны проекта.

### Фрейм (<a href="https://github.com/Chilikov/frameLoader/tree/master/example/productAPI/frame/index.html">`frame/index.html`</a>)
Для инициализации на стороне фрейма используется `FrameListener`.

### Frame.js (<a href="https://github.com/Chilikov/frameLoader/tree/master/example/productAPI/frame/frame.js">frame/frame.js</a>)
<pre lang="javascript">
listener = new FrameListener();
</pre>
Данный код позволяет установить связь целевого окна с `iframe`.

Слушатели сообщений от целевого окна могут быть добавлены при необходимости.

<pre lang="javascript">
listener.on('load', function () {
    listener.style({width: '100%', height: '300px'});
});
</pre>
Слушатель события `load` устанавливает начальные размеры `iframe` как только связь с фреймом будет установлена.

<pre lang="javascript">
listener.on('message', function (data) {
    document.querySelector('#inbox').innerHTML = data.message || '';
});
</pre>
Слушатель события `message` отображает текст сообщения, которое было получено с целевого окна.