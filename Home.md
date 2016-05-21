# Graphite View

## Major Classes

### GraphicContainer
* GraphicContainer wraps and manages a given HTMLElement which will contain graphical contents.
```js
    interface GraphicContainer {
        void setElement(HTMLElement element);
        HTMLElement getElement();
        void setEventReceiver(HTMLElement element);
        HTMLElement getEventReceiver();
        void setContents(Widget contents);
        Widget getContents();
        void setGraphicContextFactory(GraphicContextFactory Factory);
        GraphicContextFactory getGraphicContextFactory();
        GraphicContext getGraphicContext();
    };
```
```html
    <div id='container'></div>
```
```js
    //Pseudo code.
    var element = document.getElementById('container');
    var container = new GraphicContainer(element, GraphicContextFactory);
```
* GraphicContainer provides a way to setup user's content root.
```js
    //Pseudo code.
    var userContentRoot = new SomeWidget();
    container.setContents(userContentRoot);
```
* GraphicContainer should create and return GraphicContext.
```js
    //Pseudo code.
    var graphicContext = container.getGraphicContext();
```
* GraphicContainer has an EventReceiver Element, which receives all the events occurred on GraphicContainer.
```js
    //Pseudo code.
    var mask = container.getEventReceiver();
```

### GraphicContext
* GraphicContext is a place which user's contents will be painted.
```js
    interface GraphicContext {
        Layer getLayer(in String id);
        Widget getContextRoot();
    };
```
* GraphicContext provides ways to access specific graphic contexts such as svg, document, connection, grid, feedback, guide, handle, mask, viewport and any user defined graphic context.
```js
    var svgLayer = graphicContext.getLayer('SVG_LAYER');
    var rect = new Rect();
    svgLayer.append(rect);
```
* GraphicContext can be configured by user defined GraphicContextFactory. Without user defined GraphicContextFactory, GraphicContainer makes default contexts(layers) using DefaultGraphicContextFactory.
![image](https://cloud.githubusercontent.com/assets/7447396/15447759/6f74ff06-1f87-11e6-9cf9-dfc82b43b1fc.png)

### GraphicContextFactory
* GraphicContextFactory constructs a structure for GraphicContext.
```js
    interface GraphicContextFactory {
        GraphicContext createGraphicContext();
    };
```
* Basically and internally, DefaultGraphicContextFactory will be used.
* If you need custom layer structure for GraphicContext, you can make your own GraphicContextFactory.
```js
    var shell = new GraphiteShell('container', SomeGraphicContextFactory);
```
* GraphicContextFactory should inherits GraphicContextFactory abstract constructor.