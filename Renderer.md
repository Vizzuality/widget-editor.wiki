The Renderer is a companion [React](https://reactjs.org/) component for the widget-editor. It's only task is to render a widget for display.

Though the chart widgets could be potentially rendered directly with the [Vega runtime](https://vega.github.io/vega/docs/api/parser/) and the map widgets with [Leaflet](https://leafletjs.com/), the Renderer is an out-of-the-box solution that doesn't require further code. In addition, it is compatible with the chart widgets' custom legend and tooltip format.

## Table of content

- [Installation](#installation)
- [Props](#props)

## Installation

As the widget-editor, the Renderer needs an adapter. In this example, we'll use the [Resource Watch one](https://github.com/Vizzuality/widget-editor/wiki/Resource-Watch's-adapter).

Please note it needs a [React](https://reactjs.org/) and [Redux](https://redux.js.org/) environment.

The first step is to install the dependencies:
```bash
yarn add @widget-editor/widget-editor @widget-editor/renderer @widget-editor/rw-adapter
```

Then hook the editor to your Redux setup:
```js
import { createStore, combineReducers, applyMiddleware } from 'redux';
import { reducers, middleware, sagas } from '@widget-editor/widget-editor';

const initStore = (initialState = {}) => {
  const appReducers = combineReducers({
    ...reducers,
  });

  const store = createStore(appReducers, initialState, applyMiddleware(middleware));

  middleware.run(sagas);

  return { store };
};
```

Finally, render the widget:
```jsx
import Renderer from '@widget-editor/renderer';
import RwAdapter from '@widget-editor/rw-adapter';

// The widgetConfig is an object that contains the widget's configuration. It is part of the widget-editor's output.
const widgetConfig = {};

const App = () => <Renderer adapter={RwAdapter} widgetConfig={widgetConfig} />;

export default App;
```

## Props

Below is the list of props the `Renderer` component accepts:

Name | Mandatory | Default value | Description
-----|-----------|---------------|------------
`adapter: `[`Adapter`](https://github.com/Vizzuality/widget-editor/blob/develop/src/packages/types/src/adapter.ts) | Yes | − | The adapter is an essential part of the Renderer.
`widgetConfig: `[`widgetConfig`](https://github.com/Vizzuality/widget-editor/blob/develop/src/packages/types/src/widget.ts#L94-L124) | Yes | − | The `widgetConfig` object of the widget.
`thumbnail: boolean` | No | `false` | For charts widgets only. It removes some elements of the visualization such as the tooltip and axes in order to generate a thumbnail.
`interactionEnabled: boolean` | No | `true` | For map widgets only. When set to `false`, the map can't be panned, dragged or zoomed.