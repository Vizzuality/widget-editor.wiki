It is possible to use the widget editor "renderer" externally outside of the editor. You can do this by importing the renderer from the widget editor package. The renderer is only the view layer of a widget and is considered dumb. We use the renderer internally for the editor to display your visualization.

```javascript
import RwAdapter from "@widget-editor/rw-adapter";
import Renderer from "@widget-editor/renderer";

const App = () => {
  return (
     <Renderer
       adapter={RwAdapter}
       {...properties}
     />
  )
}

```

Available properties include: 

```
adapter(required): your desired adapter
standalone(default true): should the renderer be used standalone from the editor
widgetConfig(default null): If standalone you need to provide a widget config to the renderer
thumbnail(default false): Renders your visualization without any axes.
interactionEnabled(default true MAP ONLY): Determines if a user can interact with a map as in (zoom, pan etc)
```

