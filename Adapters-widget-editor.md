## Adapter Documentation

If you want to configure the widget editor as you please, you can do so with the help of an `Adapter`. 

Jump to a specific section

1. [Introduction](#An-adapter-is-a-set-of-functionality-that-the-widget-editor-uses-to)
2. [Adapter Requirements](#Requirements-for-an-Adapter) 
3. [Minimal implementation](#Minimal-implementation-of-a-new-adapter)
4. [Data flow control](#Data-flow-control)
5. [Disable or enable editor functionallity](#Control-what-the-WidgetEditor-should-display-and-allow)
6. [Customize vega chart theming](#Adapter-theming)

### An adapter is a set of functionality that the widget editor uses to 

1. Fetch the necessary data
   - An adapter controls what api to consume to get the necessary information. For example, the RwAdapter utilizes the resource watch api.
   - You don't need an api to make the widget editor work, as long as the widget editor has access to: **dataset, fields & layers**
2. Controls how data should be saved
   - With an adapter, you can control what data should be saved. **All api calls necessary to save the widget editor data needs to be written within the client itself**. It's not the job of the widget editor. The widget editor only returns the modified data and the client needs to save that information somewhere.   
3. Advanced styling controls for vega
   - You can modify the theme of your vega charts by writing some vega syntax for each chart type. This is useful if you need to adapt the widget editor to your brand. 


### Requirements for an Adapter

Adapters require a few functions to be defined, otherwise, the widget editor will not compile. 

#### Required functions

1. `getDataset` 
2. `getFields`
3. `getData`

These functions are used by the `@core/data service` to render the widget editor. As the widget editor requires dataset, fields related to that dataset and data so we can display a widget. 

### Minimal implementation of a new adapter 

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

### Data flow control 

An Adapter also controls what information we are interested in. These fields should match your widget payload defined either in the API or your static markup. The widget editor will display a warning but will still work if you define properties that do not exist within the markup of your widget. This allows us to do a more optimized check for changes within the WidgetEditor. 

```typescript
import { Adapter, WidgetEditor } from "@packages/types";

class MyAdapter implements Adapter {
  // These are the parameters we are interested in
  // These will be returned if they are changed @ the onSave callback prop passed from client
  widget_params = [
    "chartType",
    "visualizationType",
    "limit",
    "value",
    "category",
    "color",
    "size",
    "orderBy"
  ];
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

### Adapter specific payload

Within the adapter, you can send specific information that is considered static information. But is required for the consumer api to save information. In RW, for example, we need `application` and `environment`. Example of how to define additional payload. 

```typescript
import { Adapter, WidgetEditor } from "@packages/types";

class RwAdapter implements Adapter {
  // Define any static configuration as you please
  applications = ["rw"];
  env = "production";
  locale = "en";
  
  // Payload method gets called and attached to the `onSave` callback 
  payload() {
    return {
      applications: this.applications,
      env: this.env
    };
  }
}
```

## Control what the WidgetEditor should display and allow 

Sometimes you don't want all the functionality of the widget editor. You can define in your adapter what charts to display using the `allowedCharts` configuration, and you can control what options to display using the `disableOptions` configuration.

### Available charts (all enabled by default)

1. `pie`
2. `bar`
3. `scatter`

### Available options (all enabled by default)

1. `change-theme` 
2. `advanced-editor` renders the advanced editor tab that allows users to edit vega configuration manually
3. `map` renders all map options and map view
4. `table-view` renders a table view for all your widget data and its options

### Sample implementation

```typescript
import { Adapter, WidgetEditor } from "@packages/types";

class MyAdapter implements Adapter {
  allowedCharts: WidgetEditor.AllowedCharts = ['pie', 'bar', 'scatter'],
  disableOptions: WidgetEditor.DisableOptions = ['change-theme', 'advanced-editor', 'map', 'table-view']
}
```

### I want to use the RwAdapter but not all options?

If you want to use the RW api implementation but customize for example charts or available options, you can just extend any Adapter. In the example below we are extending the RwAdapter but disabling some options we don't need in our case. 

```typescript
import { Adapter, WidgetEditor } from "@packages/types";
import { RwAdapter } from "@adapters/rw-adapter";

class MyAdapter implements Adapter extends RwAdapter {
  allowedCharts: WidgetEditor.AllowedCharts = ['pie', 'bar'],
  disableOptions: WidgetEditor.DisableOptions = ['advanced-editor', 'map', 'table-view'],
  enviroment: 'staging'
}
```

## Adapter theming  

As you know you can pass a `theme` prop to the widget editor, but that only controls the style of the general editor, not the charts. If you need a new chart look matching your brand you can overwrite the default vega configuration globally or charts specifically. For custom configuration, vega knowledge is required and specification can be found [here](https://vega.github.io/vega/docs/)

```typescript
import { Adapter, WidgetEditor } from "@packages/types";

class MyAdapter implements Adapter {
  // Generic default for vega, will be added to any visualization as its default configuration
  overideVegaDefaults() {
    return {} // See vega documentation for theming
  }
  // These configurations below will get added specificly to the active chart type
  vegaBarSpecific(): WidgetEditor.vega {
    return {} // See vega documentation for theming
  }
  vegaPieSpecific(): WidgetEditor.vega {
    return {} // See vega documentation for theming
  }
  vegaScatterSpecific(): WidgetEditor.vega {
    return {} // See vega documentation for theming
  }
}
``` 