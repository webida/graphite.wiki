# Graphite View

## Major Classes

### GraphicContainer
* GraphicContainer wraps and manages a given HTMLElement which will contain graphical contents.
```html
    <div id='container'></div>
```
```js
    var shell = new GraphiteShell('container');
```
* GraphicContainer creates GraphicContext.
```js
    //GraphicContainer.getGraphicContext API
    GraphicContainer.getGraphicContext();
```
* GraphicContainer provides a way to setup user's content root.
```js
    //GraphiteShell.contents API
    contents: function (widget) {
        if (widget) {
            this.getContainer().contents(widget);
        } else {
            return this.getContainer().contents();
        }
    },
```

### GraphicContext
* GraphicContext is a place which user's contents will be painted.
* GraphicContext provides ways to access specific graphic contexts such as svg, document, connection, grid, feedback, guide, handle, mask, viewport and any user defined graphic context.
* GraphicContext can be configured by user defined GraphicContextFactory. Without user defined GraphicContextFactory, GraphicContainer makes default contexts(layers) using DefaultGraphicContextFactory.
![image](https://cloud.githubusercontent.com/assets/7447396/15447759/6f74ff06-1f87-11e6-9cf9-dfc82b43b1fc.png)

### GraphicContextFactory
* GraphicContextFactory constructs a structure for GraphicContext.
* Basically and internally, DefaultGraphicContextFactory will be used.
* If you need custom layer structure for GraphicContext, you can make your own GraphicContextFactory.
* GraphicContextFactory should inherits GraphicContextFactory abstract constructor.
* GraphicContextFactory should implement two methods, getContextRoot(), getGraphicContext().
```js
    var shell = new GraphiteShell('container', SomeGraphicContextFactory);
    //SomeGraphicContextFactory should inherit GraphicContextFactory.
```