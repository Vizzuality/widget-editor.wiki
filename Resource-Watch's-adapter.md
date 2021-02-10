The Resource Watch adapter is an adapter designed specifically to handle datasets, widgets and layers from the [Resource Watch API](https://resource-watch.github.io/doc-api/). It is currently the only first-party adapter available for the widget-editor, but third-party adapters can easily be created through [this guide](https://github.com/Vizzuality/widget-editor/wiki/Adapters).

## Table of content

- [Installation](#installation)
- [Customization](#customization)

## Installation

Being a first-party adapter, the Resource Watch adapter is available as a widget-editor package.

To install it, run the following command:
```bash
yarn add @widget-editor/rw-adapter
```

It is then available as a default export:
```js
import RwAdapter from '@widget-editor/rw-adapter';
```

## Customization

The adapter comes with these default environment variables:

Name | Default value | Description
-----|---------------|-------------
`endpoint: string` | `'https://api.resourcewatch.org/v1'` | Base URL of the endpoints where the requests are made.
`env: string` | `'production'` | The API environment to use.
`applications: string[]` | `['rw']` | The applications to get the datasets, widgets, layers, etc. from.
`locale: string` | `'en'` | The 2-letter ISO code of the locale of the metadata.
`userToken: string` | − | The token of the user without the “Bearer ” part. It is needed to retrieve the user's custom areas.

If you wish to modify any of them, please use [this guide](https://github.com/Vizzuality/widget-editor/wiki/Widget-editor#Adapter's-customization) on how to use the editor's `AdapterModifier` helper.