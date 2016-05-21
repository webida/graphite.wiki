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
    graphicContainer.createGraphicContext();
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
* GraphicContext provides ways to access specific graphic contexts such as svg, document, connection, grid, feedback, guide, handle, mask, viewport and any user defined graphic context.
* GraphicContext can be configured by user defined GraphicContextFactory. Without user defined GraphicContextFactory, GraphicContainer makes default contexts(layers) using DefaultGraphicContextFactory.
![image](https://cloud.githubusercontent.com/assets/7447396/15447684/29bf0d28-1f85-11e6-9c08-9b4e5b90f0b6.png)
