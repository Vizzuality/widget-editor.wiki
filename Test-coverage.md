The widget-editor is utilizing unit tests for some critical parts of the app, currently, we are having test coverage for our [adapters](https://github.com/Vizzuality/widget-editor/wiki/Adapters) and our state proxy that handles all the routing for our application data.

## Adapters

When it comes to the adapters, there is currently only one first-party, the [Resource Watch's adapter](https://github.com/Vizzuality/widget-editor/wiki/Resource-Watch's-adapter). Its [tests](https://github.com/Vizzuality/widget-editor/blob/develop/src/adapters/rw-adapter/__tests__/rw-adapter.test.ts) make sure that all of the public methods that interact and serialize data come back with expected results. They cover methods such as the one that get a dataset, widget or layer, and the serialization we perform in each of them to format the data as the widget-editor expects.

## State proxy

The state proxy handles all the data routing and lets the editor know when to trigger renders. In this case, the [tests](https://github.com/Vizzuality/widget-editor/blob/develop/src/packages/core/__tests__/state-proxy/state-proxy.test.ts) simply make sure the state proxy updates when it's supposed to.