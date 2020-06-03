The editor exposes some useful hooks for you to implement in your app. This is useful if you want to have a more programmatic integration within your app. 

> Available from version `2.1.1`

## The `getEditorState` hook

This hook gives you the editors state and also a serialized payload based on your adapter. This hook keeps its internal cache, so you don't have to worry about `state`. Whenever this hook gets called it will be the latest state of the editor.

### Example usage

```javascript
import { getEditorState } from "@widget-editor/widget-editor";

function saveWidget() {
 const state = getEditorState();
}
```

When `getEditorState` gets called, you will receive an object with:

1. `payload`, this is using your adapter to serialize the editor state into the desired API payload that you then can input into a save widget call.
2. `editorState`, this is the entire state of the editor without any serialization. 

## The `ModifyEditorState` hook

This hooks makes it possible to modify current configuration within the editor programatically. This will modify the configuration node within the editor store. It takes an object, it can be anything you like, but remember if you add custom properties, you need to reflect that within your adapter. 

This hooks returns a void, and internally just calls a dispatch to update the configuration. Internal sagas will determine if an update to the UI is necessary. This hooks is considered dum and does not validate what you send into the editor. Its up to you to make sure the data is represented correctly.  

### Example usage

```javascript
import { ModifyEditorState } from "@widget-editor/widget-editor";

function modifyTitle(title) {
 ModifyEditorState({ title }); // Calls dispatch similar to when users modify title within the editor input.
}
```

## The `AdapterModifier` hook

This will modify any default properties available in the adapter, it takes an `adapter` and an `object` as a second param with whatever property you want to modify in the current adapter. If a property does not exist it will throw a `property not found` error.


### Example usage

```javascript
import RwAdapter from "@widget-editor/rw-adapter";

import WidgetEditor, {
  AdapterModifier,
} from "@widget-editor/widget-editor";


const App = () => {
 return (
     <WidgetEditor
      adapter={AdapterModifier(RwAdapter, {
        endpoint: "https://another-api.com",
      })}
    />
  )
}
```

## The `GetAdapterAvailableProps` hook

This hook is meant for development only, this will list all available properties in the current adapter within your development console. 

### Example usage

```javascript
import RwAdapter from "@widget-editor/rw-adapter";

import {
  GetAdapterAvailableProps,
} from "@widget-editor/widget-editor";

GetAdapterAvailableProps(RwAdapter);
```
