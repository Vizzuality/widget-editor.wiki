The widget editor is utilizing unit tests for some critical parts of the app, currently, we are having test coverage for our [adapters](https://github.com/Vizzuality/widget-editor/wiki/Adapters) and our state proxy that handles all the routing for our application data.

## Adapters

When it comes to our adapters we currently have one, the rw adapter, with this one we make sure that all of our public methods for interacting and serializing data coming back from the RW API returns as expected. This included these important methods: getting widgets/layers/dataset + the serialization we do on top of this call. All tests for our rw adapter can be located [here](https://github.com/Vizzuality/widget-editor/blob/develop/src/adapters/rw-adapter/__tests__/rw-adapter.test.ts)

## State proxy

Our state proxy handles all the data routing and lets the editor knows when things should update. Here we are simply testing and making sure the state proxy updates when it's supposed to. All these tests can be found [here](https://github.com/Vizzuality/widget-editor/blob/develop/src/packages/core/__tests__/state-proxy/state-proxy.test.ts). 