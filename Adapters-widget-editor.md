An adapter allows you to connect any data source and configure the editor as you please. 

With an adapter you can: 

Connect your data sources with some simple exposed functions. 
Add custom default graph styles that match your brand.

## What can an adapter do? 

The adapter has a basic interface that requires some functions to be defined. As the widget is dependent on:
 
* Dataset  
* Fields
* WidgetData 

### What is a dataset? 

A dataset defines what the widget represents. What the widget editor requires from a dataset is: 

* Name (name of the dataset)
* ID (unique dataset id) 

## What are fields? 

Fields tell the widget editor what areas we can use to modify the visualization. 

### What is widgetData?

self-explanatory, the widget data is used to represent information within the vega chart. 

## Implementing an adapter 

Here is the required syntax for a new adapter. All these functions require a promise, so if you have non api call sources, make sure to return them as a promise. 

```typescript
import { Adapter, WidgetEditor } from "@packages/types";

class MyAdapter implements Adapter {
  getDataset(): WidgetEditor.dataset {
    // <promise dataset>
  }

  getFields(): WidgetEditor.fields {
    // <promise fields> 
  }

  getData(): WidgetEditor.data {
    // <promise data> 
  }
}
```

### Optional, Control what you want the user to modify, have access to 

```typescript
import { Adapter, WidgetEditor } from "@packages/types";

class MyAdapter implements Adapter {
  allowedCharts: WidgetEditor.AllowedCharts = ['pie', 'bar', 'scatter'],
  disableOptions: WidgetEditor.DisableOptions = ['change-theme', 'advanced-editor', 'map', 'table-view']
}
```

#### Charts we support are (all enabled by default): 

* pie
* bar
* scatter

#### Options you can disable (all enabled by default)

* map (this disables the map view in the editor
* change-theme (if you don't want to allow users to modify the theme) 
* advanced-editor (if you don't want users to modify the vega schema themself)
* table-view (disables the table view) 

### Extend exsisting adapter

We currently have a default adapter `RwAdapter` if you want to use it but control options you can simply extend it like this: 

```typescript
import { Adapter, WidgetEditor } from "@packages/types";
import { RwAdapter } from "@adapters/rw-adapter";

class MyAdapter implements Adapter extends RwAdapter {
  // We will inherit all api call logic by default
  // here you can modify options or set your default chart themes as you please 
  allowedCharts: WidgetEditor.AllowedCharts = ['pie', 'bar', 'scatter'],
  disableOptions: WidgetEditor.DisableOptions = ['change-theme', 'advanced-editor', 'map', 'table-view'],
  enviroment: 'staging'
}
```


### Optional, pass custom styles to graphs

Sometimes you want to match your graph styles with your brand. You can pass custom default graph styles, but remember, the user can override these with their custom styles within the editor.

```typescript
import { Adapter, WidgetEditor } from "@packages/types";

class MyAdapter implements Adapter {
  setBarTheme(): WidgetEditor.vega {
    return {} // See vega documentation for theming
  }
    
  setPieTheme(): WidgetEditor.vega {
    return {} // See vega documentation for theming
  }
}
``` 