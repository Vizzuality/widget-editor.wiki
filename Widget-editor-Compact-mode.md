Compact mode for the widget editor renders a new layout with all options overlayed instead of next to the visualization. This allows the editor to be embedded in small spaces like in `Resource Watch`.

Initializing compact mode: 

```javascript
<WidgetEditor
  compact={true} // Default is false
/>
```
 
![Compact mode](https://github.com/Vizzuality/widget-editor/blob/master/assets/compact-mode.png)

Clicking on settings will open the editor options in the same interface as the standard layout, but keep it overlayed. 

The compact mode will have a `min-height` defined (to be decided) so the visualization always has a standard ratio. 