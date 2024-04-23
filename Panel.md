## Description

The `Panel` element is a complex element.

You can see it as an HTML `<div>` equivalent.

## Styling

The `Panel` element doesn't have any special styling.

It can be selected from css this way :
```css
Panel {
  ...
}
```

## Javascript

TODO

## References

| Property Name          | Type    | ReadOnly | Description                             |
|------------------------|---------|----------|-----------------------------------------|
| activationenabled      | bool    |          |                                         |
| actuallayoutheight    | float   | X        |                                         |
| actuallayoutwidth      | float   | X        |                                         |
| actualuiscale_x        | float   | X        |                                         |
| actualuiscale_y        | float   | X        |                                         |
| actualxoffset          | float   | X        |                                         |
| actualyoffset          | float   | X        |                                         |
| checked                | bool    |          |                                         |
| contentheight          | float   | X        |                                         |
| contentwidth           | float   | X        |                                         |
| defaultfocus           | cstring |          |                                         |
| desiredlayoutheight    | float   | X        |                                         |
| desiredlayoutwidth     | float   | X        |                                         |
| enabled                | bool    |          |                                         |
| hittest                | bool    |          |                                         |
| hittestchildren        | bool    |          |                                         |
| id                     | cstring | X        |                                         |
| inputnamespace         | cstring |          |                                         |
| layoutfile             | cstring | X        |                                         |
| paneltype              | cstring | X        |                                         |
| rememberchildfocus     | bool    |          |                                         |
| scrolloffset_x         | float   | X        |                                         |
| scrolloffset_y         | float   | X        |                                         |
| selectionpos_x         | float   |          |                                         |
| selectionpos_y         | float   |          |                                         |
| style                  | unknown | X        |                                         |
| tabindex               | float   |          |                                         |
| visible                | bool    |          |                                         |

| Method Name                        | Signature                                   | Description                             |
|------------------------------------|---------------------------------------------|-----------------------------------------|
| AddClass                           | void Panel.AddClass( cstring )              |                                         |
| ApplyStyles                        | void Panel.ApplyStyles( bool )              |                                         |
| BAcceptsFocus                      | bool Panel.BAcceptsFocus()                  |                                         |
| BAcceptsInput                      | bool Panel.BAcceptsInput()                  |                                         |
| BAscendantHasClass                 | bool Panel.BAscendantHasClass( cstring )    |                                         |
| BCanSeeInParentScroll              | bool Panel.BCanSeeInParentScroll()          |                                         |
| BCreateChildren                    | bool Panel.BCreateChildren( cstring )       |                                         |
| BHasClass                          | bool Panel.BHasClass( cstring )             |                                         |
| BHasDescendantKeyFocus             | bool Panel.BHasDescendantKeyFocus()         |                                         |
| BHasHoverStyle                     | bool Panel.BHasHoverStyle()                 |                                         |
| BHasKeyFocus                       | bool Panel.BHasKeyFocus()                   |                                         |
| BHasLayoutSnippet                  | bool Panel.BHasLayoutSnippet( cstring )     |                                         |
| BIsTransparent                     | bool Panel.BIsTransparent()                 |                                         |
| BLoadLayout                        | bool Panel.BLoadLayout( cstring , bool , bool ) |                                     |
| BLoadLayoutFromString              | void Panel.BLoadLayoutFromString( js_raw_arg ) |                                    |
| BLoadLayoutSnippet                 | bool Panel.BLoadLayoutSnippet( cstring )    |                                         |
| BReadyForDisplay                   | bool Panel.BReadyForDisplay()               |                                         |
| BScrollParentToFitWhenFocused      | bool Panel.BScrollParentToFitWhenFocused()  |                                         |
| Children                           | unknown Panel.Children()                    |                                         |
| ClearPanelEvent                    | void Panel.ClearPanelEvent( cstring )       |                                         |
| ClearPropertyFromCode              | void Panel.ClearPropertyFromCode( unknown ) |                                         |
| CreateCopyOfCSSKeyframes           | unknown Panel.CreateCopyOfCSSKeyframes( cstring ) |                                  |
| Data                               | void Panel.Data( js_raw_arg )               |                                         |
| DeleteAsync                        | void Panel.DeleteAsync( float )             |                                         |
| DeleteKeyframes                    | void Panel.DeleteKeyframes( unknown )       |                                         |
| FindChild                          | unknown Panel.FindChild( cstring )          |                                         |
| FindChildInLayoutFile              | unknown Panel.FindChildInLayoutFile( cstring ) |                                     |
| FindChildrenWithClassTraverse      | unknown Panel.FindChildrenWithClassTraverse( cstring ) |                             |
| FindChildTraverse                  | unknown Panel.FindChildTraverse( cstring )  |                                         |
| GetAttributeInt                    | int32 Panel.GetAttributeInt( cstring , int32 ) |                                     |
| GetAttributeString                 | cstring Panel.GetAttributeString( cstring , cstring ) |                                |
| GetAttributeUInt32                 | uint32 Panel.GetAttributeUInt32( cstring , uint32 ) |                                 |
| GetChild                           | unknown Panel.GetChild( int32 )             |                                         |
| GetChildCount                      | int32 Panel.GetChildCount()                 |                                         |
| GetChildIndex                      | int32 Panel.GetChildIndex( unknown )        |                                         |
| GetLayoutFileDefine                | cstring Panel.GetLayoutFileDefine( cstring ) |                                     |
| GetParent                          | unknown Panel.GetParent()                   |                                         |
| GetPositionWithinWindow            | unknown Panel.GetPositionWithinWindow()     |                                         |
| IsDraggable                        | bool Panel.IsDraggable()                    |                                         |
| IsSelected                         | bool Panel.IsSelected()                     |                                         |
| IsSizeValid                        | bool Panel.IsSizeValid()                    |                                         |
| LoadLayoutAsync                    | void Panel.LoadLayoutAsync( cstring , bool , bool ) |                                 |
| LoadLayoutFromStringAsync          | void Panel.LoadLayoutFromStringAsync( cstring , bool , bool ) |                           |
| MoveChildAfter                     | void Panel.MoveChildAfter( unknown , unknown ) |                                      |
| MoveChildBefore                    | void Panel.MoveChildBefore( unknown , unknown ) |                                     |
| RegisterForReadyEvents             | void Panel.RegisterForReadyEvents( bool )   |                                         |
| RemoveAndDeleteChildren            | void Panel.RemoveAndDeleteChildren()        |                                         |
| RemoveClass                        | void Panel.RemoveClass( cstring )           |                                         |
| ScrollParentToMakePanelFit         | void Panel.ScrollParentToMakePanelFit( unknown , bool ) |                           |
| ScrollToBottom                     | void Panel.ScrollToBottom()                 |                                         |
| ScrollToFitRegion                  | void Panel.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) | |
| ScrollToLeftEdge                   | void Panel.ScrollToLeftEdge()               |                                         |
| ScrollToRightEdge                  | void Panel.ScrollToRightEdge()              |                                         |
| ScrollToTop                        | void Panel.ScrollToTop()                    |                                         |
| SetAcceptsFocus                    | void Panel.SetAcceptsFocus( bool )          |                                         |
| SetAttributeInt                    | void Panel.SetAttributeInt( cstring , int32 ) |                                     |
| SetAttributeString                 | void Panel.SetAttributeString( cstring , cstring ) |                                |
| SetAttributeUInt32                 | void Panel.SetAttributeUInt32( cstring , uint32 ) |                                 |
| SetDialogVariable                  | void Panel.SetDialogVariable( cstring , cstring ) |                                 |
| SetDialogVariableInt               | void Panel.SetDialogVariableInt( cstring , int32 ) |                              |
| SetDialogVariableTime              | void Panel.SetDialogVariableTime( cstring , int64 ) |                             |
| SetDisableFocusOnMouseDown         | void Panel.SetDisableFocusOnMouseDown( bool ) |                                      |
| SetDraggable                       | void Panel.SetDraggable( bool )             |                                         |
| SetFocus                           | bool Panel.SetFocus()                       |                                         |
| SetHasClass                        | void Panel.SetHasClass( cstring , bool )    |                                         |
| SetInputNamespace                  | void Panel.SetInputNamespace( cstring )     |                                         |
| SetPanelEvent                      | void Panel.SetPanelEvent( js_raw_arg )      |                                         |
| SetParent                          | void Panel.SetParent( unknown )             |                                         |
| SetReadyForDisplay                 | void Panel.SetReadyForDisplay( bool )       |                                         |
| SetScrollParentToFitWhenFocused    | void Panel.SetScrollParentToFitWhenFocused( bool ) |                                |
| SetTopOfInputContext               | void Panel.SetTopOfInputContext( bool )     |                                         |
| SwitchClass                        | void Panel.SwitchClass( cstring , cstring ) |                                         |
| ToggleClass                        | void Panel.ToggleClass( cstring )           |                                         |
| TriggerClass                       | void Panel.TriggerClass( cstring )          |                                         |
| UpdateCurrentAnimationKeyframes    | void Panel.UpdateCurrentAnimationKeyframes( unknown ) |                         |
| UpdateFocusInContext               | bool Panel.UpdateFocusInContext()           |                                         |