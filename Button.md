## Description

> [!NOTE]
> See [TextButton] if you only need a button with text

The `Button` element displays a simple button.

This elements is meant to have children, it doesn't have text by default.


## Styling

The `Button` element doesn't have any special styling.

It can be selected from css this way :
```css
Button {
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
| AddClass                           | void Button.AddClass( cstring )             |                                         |
| ApplyStyles                        | void Button.ApplyStyles( bool )             |                                         |
| BAcceptsFocus                      | bool Button.BAcceptsFocus()                 |                                         |
| BAcceptsInput                      | bool Button.BAcceptsInput()                 |                                         |
| BAscendantHasClass                 | bool Button.BAscendantHasClass( cstring )   |                                         |
| BCanSeeInParentScroll              | bool Button.BCanSeeInParentScroll()         |                                         |
| BCreateChildren                    | bool Button.BCreateChildren( cstring )      |                                         |
| BHasClass                          | bool Button.BHasClass( cstring )            |                                         |
| BHasDescendantKeyFocus             | bool Button.BHasDescendantKeyFocus()        |                                         |
| BHasHoverStyle                     | bool Button.BHasHoverStyle()                |                                         |
| BHasKeyFocus                       | bool Button.BHasKeyFocus()                  |                                         |
| BHasLayoutSnippet                  | bool Button.BHasLayoutSnippet( cstring )    |                                         |
| BIsTransparent                     | bool Button.BIsTransparent()                |                                         |
| BLoadLayout                        | bool Button.BLoadLayout( cstring , bool , bool ) |                                     |
| BLoadLayoutFromString              | void Button.BLoadLayoutFromString( js_raw_arg ) |                                    |
| BLoadLayoutSnippet                 | bool Button.BLoadLayoutSnippet( cstring )   |                                         |
| BReadyForDisplay                   | bool Button.BReadyForDisplay()              |                                         |
| BScrollParentToFitWhenFocused      | bool Button.BScrollParentToFitWhenFocused() |                                         |
| Children                           | unknown Button.Children()                   |                                         |
| ClearPanelEvent                    | void Button.ClearPanelEvent( cstring )      |                                         |
| ClearPropertyFromCode              | void Button.ClearPropertyFromCode( unknown ) |                                      |
| CreateCopyOfCSSKeyframes           | unknown Button.CreateCopyOfCSSKeyframes( cstring ) |                                  |
| Data                               | void Button.Data( js_raw_arg )              |                                         |
| DeleteAsync                        | void Button.DeleteAsync( float )            |                                         |
| DeleteKeyframes                    | void Button.DeleteKeyframes( unknown )      |                                         |
| FindChild                          | unknown Button.FindChild( cstring )         |                                         |
| FindChildInLayoutFile              | unknown Button.FindChildInLayoutFile( cstring ) |                                     |
| FindChildrenWithClassTraverse      | unknown Button.FindChildrenWithClassTraverse( cstring ) |                             |
| FindChildTraverse                  | unknown Button.FindChildTraverse( cstring ) |                                         |
| GetAttributeInt                    | int32 Button.GetAttributeInt( cstring , int32 ) |                                     |
| GetAttributeString                 | cstring Button.GetAttributeString( cstring , cstring ) |                                |
| GetAttributeUInt32                 | uint32 Button.GetAttributeUInt32( cstring , uint32 ) |                                 |
| GetChild                           | unknown Button.GetChild( int32 )            |                                         |
| GetChildCount                      | int32 Button.GetChildCount()                |                                         |
| GetChildIndex                      | int32 Button.GetChildIndex( unknown )       |                                         |
| GetLayoutFileDefine                | cstring Button.GetLayoutFileDefine( cstring ) |                                     |
| GetParent                          | unknown Button.GetParent()                  |                                         |
| GetPositionWithinWindow            | unknown Button.GetPositionWithinWindow()    |                                         |
| IsDraggable                        | bool Button.IsDraggable()                   |                                         |
| IsSelected                         | bool Button.IsSelected()                    |                                         |
| IsSizeValid                        | bool Button.IsSizeValid()                   |                                         |
| LoadLayoutAsync                    | void Button.LoadLayoutAsync( cstring , bool , bool ) |                                 |
| LoadLayoutFromStringAsync          | void Button.LoadLayoutFromStringAsync( cstring , bool , bool ) |                           |
| MoveChildAfter                     | void Button.MoveChildAfter( unknown , unknown ) |                                      |
| MoveChildBefore                    | void Button.MoveChildBefore( unknown , unknown ) |                                     |
| RegisterForReadyEvents             | void Button.RegisterForReadyEvents( bool )  |                                         |
| RemoveAndDeleteChildren            | void Button.RemoveAndDeleteChildren()       |                                         |
| RemoveClass                        | void Button.RemoveClass( cstring )          |                                         |
| ScrollParentToMakePanelFit         | void Button.ScrollParentToMakePanelFit( unknown , bool ) |                           |
| ScrollToBottom                     | void Button.ScrollToBottom()                |                                         |
| ScrollToFitRegion                  | void Button.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) | |
| ScrollToLeftEdge                   | void Button.ScrollToLeftEdge()              |                                         |
| ScrollToRightEdge                  | void Button.ScrollToRightEdge()             |                                         |
| ScrollToTop                        | void Button.ScrollToTop()                   |                                         |
| SetAcceptsFocus                    | void Button.SetAcceptsFocus( bool )         |                                         |
| SetAttributeInt                    | void Button.SetAttributeInt( cstring , int32 ) |                                     |
| SetAttributeString                 | void Button.SetAttributeString( cstring , cstring ) |                                |
| SetAttributeUInt32                 | void Button.SetAttributeUInt32( cstring , uint32 ) |                                 |
| SetDialogVariable                  | void Button.SetDialogVariable( cstring , cstring ) |                                 |
| SetDialogVariableInt               | void Button.SetDialogVariableInt( cstring , int32 ) |                              |
| SetDialogVariableTime              | void Button.SetDialogVariableTime( cstring , int64 ) |                             |
| SetDisableFocusOnMouseDown         | void Button.SetDisableFocusOnMouseDown( bool ) |                                      |
| SetDraggable                       | void Button.SetDraggable( bool )            |                                         |
| SetFocus                           | bool Button.SetFocus()                      |                                         |
| SetHasClass                        | void Button.SetHasClass( cstring , bool )  |                                         |
| SetInputNamespace                  | void Button.SetInputNamespace( cstring )    |                                         |
| SetPanelEvent                      | void Button.SetPanelEvent( js_raw_arg )     |                                         |
| SetParent                          | void Button.SetParent( unknown )            |                                         |
| SetReadyForDisplay                 | void Button.SetReadyForDisplay( bool )      |                                         |
| SetScrollParentToFitWhenFocused    | void Button.SetScrollParentToFitWhenFocused( bool ) |                                |
| SetTopOfInputContext               | void Button.SetTopOfInputContext( bool )    |                                         |
| SwitchClass                        | void Button.SwitchClass( cstring , cstring ) |                                         |
| ToggleClass                        | void Button.ToggleClass( cstring )          |                                         |
| TriggerClass                       | void Button.TriggerClass( cstring )         |                                         |
| UpdateCurrentAnimationKeyframes    | void Button.UpdateCurrentAnimationKeyframes( unknown ) |                         |
| UpdateFocusInContext               | bool Button.UpdateFocusInContext()          |                                         |