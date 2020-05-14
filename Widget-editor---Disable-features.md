With the editor, you can disable features if they are not needed in your application. All features are lazy-loaded so if you disable them they won't be included in the final bundle. Below you can see a list of features you currently can disable. 

```
typography - Disables all typography options
theme-selection - Disables the functionality to select and use themes
advanced-editor - Disables the advanced JSON editor
table-view - Disables the table view. 
```

### How to use

Provide the disabled property to your widget editor instance. It requires an array of the options listed above. By default, all features are enabled.

```jsx
<WidgetEditor
   disable={[options here]}
/>
```

### Example

The example below disables the theme selection option. 

```jsx
<WidgetEditor
   disable={['theme-selection']}
/>
```

### Disable save/info or both

The editor has two properties where you can disable these button interactions. They are not part of the disable prop as they are not considered "features" 

### Example

The example below disables both the info button and the save button.

```jsx
<WidgetEditor
  enableInfo={false}
  enableSave={false}
/>
```

