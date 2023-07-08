# Core API

Method Name | Signature | Description
-- | -- | --
AsyncWebRequest | void $.AsyncWebRequest( js_raw_arg ) | Make a web request
CancelScheduled | void $.CancelScheduled( js_raw_arg ) | Cancelse a scheduled function
CreatePanel | void $.CreatePanel( js_raw_arg ) | Create a new panel
DbgIsReloadingScript | void $.DbgIsReloadingScript( js_raw_arg ) | Call during JS startup code to check if script is being reloaded
DefineEvent | void $.DefineEvent( js_raw_arg ) | Define an event
DefinePanelEvent | void $.DefinePanelEvent( js_raw_arg ) | Define an panel event
DispatchEvent | void $.DispatchEvent( js_raw_arg ) | Dispatch an event
DispatchEventAsync | void $.DispatchEventAsync( js_raw_arg ) | Dispatch an event to occur later
Each | void $.Each( js_raw_arg ) | Call a function on each given item
FindChildInContext | void $.FindChildInContext( js_raw_arg ) | Find an element
GetContextPanel | void $.GetContextPanel( js_raw_arg ) | Get the current panel context
HTMLEscape | void $.HTMLEscape( js_raw_arg ) | $.HTMLEscape(str, truncate=false). Converts str, which must be 2048 utf-8 bytes or shorter, into an HTML-safe version. If truncate=true, too long strings will be truncated instead of throwing an exception
Language | void $.Language( js_raw_arg ) | Get the current language
LoadKeyValuesFile | void $.LoadKeyValuesFile( js_raw_arg ) | Load a named key values file and return as JSO
Localize | void $.Localize( js_raw_arg ) | Localize a string
LocalizeSafe | void $.LocalizeSafe( js_raw_arg ) | Localize a string, but return empty string if the localization token is not found
Msg | void $.Msg( js_raw_arg ) | Log a message
PlaySoundEvent | void $.PlaySoundEvent( js_raw_arg ) | $.PlaySoundEvent(str). Plays the named sound event.
RegisterEventHandler | void $.RegisterEventHandler( js_raw_arg ) | Register an event handler
RegisterForUnhandledEvent | void $.RegisterForUnhandledEvent( js_raw_arg ) | Register a handler for an event that is not otherwise handled
RegisterKeyBind | void $.RegisterKeyBind( js_raw_arg ) | Register a key binding
Schedule | void $.Schedule( js_raw_arg ) | Schedule a function to be called later
StopSoundEvent | void $.StopSoundEvent( js_raw_arg ) | $.StopSoundEvent(guid, [fadetime]). Stops the sound event. guid was returned from a previous call to PlaySoundEvent. fadetime is optional.
UnregisterEventHandler | void $.UnregisterEventHandler( js_raw_arg ) | Remove an event handler
UnregisterForUnhandledEvent | void $.UnregisterForUnhandledEvent( js_raw_arg ) | Remove an unhandled event handler
UrlDecode | void $.UrlDecode( js_raw_arg ) | $.UrlDecode(str). Decodes str, which must be 2048 utf-8 bytes or shorter, from URL-encoded form.
UrlEncode


# Blog API

Method Name | Signature | Description
-- | -- | --
RequestRSSFeed | void BlogAPI.RequestRSSFeed() | Request RSS feed of the blog. Broadcast "RSSFeedReceived" event


# Button



Property Name | Type | ReadOnly | Description
-- | -- | -- | --
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool


Method Name | Signature | Description
-- | -- | --
AddClass | void Button.AddClass( cstring ) |  
ApplyStyles | void Button.ApplyStyles( bool ) |  
BAcceptsFocus | bool Button.BAcceptsFocus() |  
BAcceptsInput | bool Button.BAcceptsInput() |  
BAscendantHasClass | bool Button.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool Button.BCanSeeInParentScroll() |  
BCreateChildren | bool Button.BCreateChildren( cstring ) |  
BHasClass | bool Button.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool Button.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool Button.BHasHoverStyle() |  
BHasKeyFocus | bool Button.BHasKeyFocus() |  
BHasLayoutSnippet | bool Button.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool Button.BIsTransparent() |  
BLoadLayout | bool Button.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void Button.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool Button.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool Button.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool Button.BScrollParentToFitWhenFocused() |  
Children | unknown Button.Children() |  
ClearPanelEvent | void Button.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void Button.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown Button.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void Button.Data( js_raw_arg ) |  
DeleteAsync | void Button.DeleteAsync( float ) |  
DeleteKeyframes | void Button.DeleteKeyframes( unknown ) |  
FindChild | unknown Button.FindChild( cstring ) |  
FindChildInLayoutFile | unknown Button.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown Button.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown Button.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 Button.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring Button.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 Button.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown Button.GetChild( int32 ) |  
GetChildCount | int32 Button.GetChildCount() |  
GetChildIndex | int32 Button.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring Button.GetLayoutFileDefine( cstring ) |  
GetParent | unknown Button.GetParent() |  
GetPositionWithinWindow | unknown Button.GetPositionWithinWindow() |  
IsDraggable | bool Button.IsDraggable() |  
IsSelected | bool Button.IsSelected() |  
IsSizeValid | bool Button.IsSizeValid() |  
LoadLayoutAsync | void Button.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void Button.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void Button.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void Button.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void Button.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void Button.RemoveAndDeleteChildren() |  
RemoveClass | void Button.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void Button.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void Button.ScrollToBottom() |  
ScrollToFitRegion | void Button.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void Button.ScrollToLeftEdge() |  
ScrollToRightEdge | void Button.ScrollToRightEdge() |  
ScrollToTop | void Button.ScrollToTop() |  
SetAcceptsFocus | void Button.SetAcceptsFocus( bool ) |  
SetAttributeInt | void Button.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void Button.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void Button.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void Button.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void Button.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void Button.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void Button.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void Button.SetDraggable( bool ) |  
SetFocus | bool Button.SetFocus() |  
SetHasClass | void Button.SetHasClass( cstring , bool ) |  
SetInputNamespace | void Button.SetInputNamespace( cstring ) |  
SetPanelEvent | void Button.SetPanelEvent( js_raw_arg ) |  
SetParent | void Button.SetParent( unknown ) |  
SetReadyForDisplay | void Button.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void Button.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void Button.SetTopOfInputContext( bool ) |  
SwitchClass | void Button.SwitchClass( cstring , cstring ) |  
ToggleClass | void Button.ToggleClass( cstring ) |  
TriggerClass | void Button.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void Button.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool Button.UpdateFocusInContext()


# Carousel

Property Name | Type | ReadOnly | Description
-- | -- | -- | --
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool


# CarouselNav

Property Name | Type | ReadOnly | Description
-- | -- | -- | --
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void CarouselNav.AddClass( cstring ) |  
ApplyStyles | void CarouselNav.ApplyStyles( bool ) |  
BAcceptsFocus | bool CarouselNav.BAcceptsFocus() |  
BAcceptsInput | bool CarouselNav.BAcceptsInput() |  
BAscendantHasClass | bool CarouselNav.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CarouselNav.BCanSeeInParentScroll() |  
BCreateChildren | bool CarouselNav.BCreateChildren( cstring ) |  
BHasClass | bool CarouselNav.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CarouselNav.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CarouselNav.BHasHoverStyle() |  
BHasKeyFocus | bool CarouselNav.BHasKeyFocus() |  
BHasLayoutSnippet | bool CarouselNav.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CarouselNav.BIsTransparent() |  
BLoadLayout | bool CarouselNav.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CarouselNav.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CarouselNav.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CarouselNav.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CarouselNav.BScrollParentToFitWhenFocused() |  
Children | unknown CarouselNav.Children() |  
ClearPanelEvent | void CarouselNav.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CarouselNav.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CarouselNav.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CarouselNav.Data( js_raw_arg ) |  
DeleteAsync | void CarouselNav.DeleteAsync( float ) |  
DeleteKeyframes | void CarouselNav.DeleteKeyframes( unknown ) |  
FindChild | unknown CarouselNav.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CarouselNav.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CarouselNav.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CarouselNav.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CarouselNav.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CarouselNav.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CarouselNav.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CarouselNav.GetChild( int32 ) |  
GetChildCount | int32 CarouselNav.GetChildCount() |  
GetChildIndex | int32 CarouselNav.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CarouselNav.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CarouselNav.GetParent() |  
GetPositionWithinWindow | unknown CarouselNav.GetPositionWithinWindow() |  
IsDraggable | bool CarouselNav.IsDraggable() |  
IsSelected | bool CarouselNav.IsSelected() |  
IsSizeValid | bool CarouselNav.IsSizeValid() |  
LoadLayoutAsync | void CarouselNav.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CarouselNav.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CarouselNav.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CarouselNav.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CarouselNav.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CarouselNav.RemoveAndDeleteChildren() |  
RemoveClass | void CarouselNav.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CarouselNav.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CarouselNav.ScrollToBottom() |  
ScrollToFitRegion | void CarouselNav.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CarouselNav.ScrollToLeftEdge() |  
ScrollToRightEdge | void CarouselNav.ScrollToRightEdge() |  
ScrollToTop | void CarouselNav.ScrollToTop() |  
SetAcceptsFocus | void CarouselNav.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CarouselNav.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CarouselNav.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CarouselNav.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CarouselNav.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CarouselNav.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CarouselNav.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CarouselNav.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CarouselNav.SetDraggable( bool ) |  
SetFocus | bool CarouselNav.SetFocus() |  
SetHasClass | void CarouselNav.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CarouselNav.SetInputNamespace( cstring ) |  
SetPanelEvent | void CarouselNav.SetPanelEvent( js_raw_arg ) |  
SetParent | void CarouselNav.SetParent( unknown ) |  
SetReadyForDisplay | void CarouselNav.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CarouselNav.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CarouselNav.SetTopOfInputContext( bool ) |  
SwitchClass | void CarouselNav.SwitchClass( cstring , cstring ) |  
ToggleClass | void CarouselNav.ToggleClass( cstring ) |  
TriggerClass | void CarouselNav.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CarouselNav.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CarouselNav.UpdateFocusInContext()


# CompetitiveMatchAPI



Method Name | Signature | Description
-- | -- | --
ActionAbandonOngoingMatch | void CompetitiveMatchAPI.ActionAbandonOngoingMatch( js_raw_arg ) |  
ActionAcknowledgePenalty | void CompetitiveMatchAPI.ActionAcknowledgePenalty( js_raw_arg ) |  
ActionMatchmaking | void CompetitiveMatchAPI.ActionMatchmaking( js_raw_arg ) |  
ActionReconnectToOngoingMatch | void CompetitiveMatchAPI.ActionReconnectToOngoingMatch( js_raw_arg ) |  
CooldownIsPermanent | void CompetitiveMatchAPI.CooldownIsPermanent( js_raw_arg ) |  
GenerateDirectChallengeCode | void CompetitiveMatchAPI.GenerateDirectChallengeCode( js_raw_arg ) |  
GetCooldownReason | void CompetitiveMatchAPI.GetCooldownReason( js_raw_arg ) |  
GetCooldownSecondsRemaining | void CompetitiveMatchAPI.GetCooldownSecondsRemaining( js_raw_arg ) |  
GetCooldownType | void CompetitiveMatchAPI.GetCooldownType( js_raw_arg ) |  
GetDirectChallengeCode | void CompetitiveMatchAPI.GetDirectChallengeCode( js_raw_arg ) |  
GetDirectChallengeCodeForClan | void CompetitiveMatchAPI.GetDirectChallengeCodeForClan( js_raw_arg ) |  
GetRotatingOfficialMapGroupCurrentState | void CompetitiveMatchAPI.GetRotatingOfficialMapGroupCurrentState( js_raw_arg ) |  
GetScrimmageRankFromPips | void CompetitiveMatchAPI.GetScrimmageRankFromPips( js_raw_arg ) |  
GetTournamentStageCount | void CompetitiveMatchAPI.GetTournamentStageCount( js_raw_arg ) |  
GetTournamentStageNameByIndex | void CompetitiveMatchAPI.GetTournamentStageNameByIndex( js_raw_arg ) |  
GetTournamentTeamCount | void CompetitiveMatchAPI.GetTournamentTeamCount( js_raw_arg ) |  
GetTournamentTeamFlagByID | void CompetitiveMatchAPI.GetTournamentTeamFlagByID( js_raw_arg ) |  
GetTournamentTeamFlagByIndex | void CompetitiveMatchAPI.GetTournamentTeamFlagByIndex( js_raw_arg ) |  
GetTournamentTeamNameByID | void CompetitiveMatchAPI.GetTournamentTeamNameByID( js_raw_arg ) |  
GetTournamentTeamNameByIndex | void CompetitiveMatchAPI.GetTournamentTeamNameByIndex( js_raw_arg ) |  
GetTournamentTeamTagByID | void CompetitiveMatchAPI.GetTournamentTeamTagByID( js_raw_arg ) |  
GetTournamentTeamTagByIndex | void CompetitiveMatchAPI.GetTournamentTeamTagByIndex( js_raw_arg ) |  
HasOngoingMatch | void CompetitiveMatchAPI.HasOngoingMatch( js_raw_arg ) |  
ShowFairPlayGuidelinesForCooldown | void CompetitiveMatchAPI.ShowFairPlayGuidelinesForCooldown( js_raw_arg ) |  
ValidateDirectChallengeCode | void CompetitiveMatchAPI.ValidateDirectChallengeCode( js_raw_arg )


# ContextMenuCustomLayout

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool


Method Name | Signature | Description
-- | -- | --
AddClass | void ContextMenuCustomLayout.AddClass( cstring ) |  
ApplyStyles | void ContextMenuCustomLayout.ApplyStyles( bool ) |  
BAcceptsFocus | bool ContextMenuCustomLayout.BAcceptsFocus() |  
BAcceptsInput | bool ContextMenuCustomLayout.BAcceptsInput() |  
BAscendantHasClass | bool ContextMenuCustomLayout.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool ContextMenuCustomLayout.BCanSeeInParentScroll() |  
BCreateChildren | bool ContextMenuCustomLayout.BCreateChildren( cstring ) |  
BHasClass | bool ContextMenuCustomLayout.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool ContextMenuCustomLayout.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool ContextMenuCustomLayout.BHasHoverStyle() |  
BHasKeyFocus | bool ContextMenuCustomLayout.BHasKeyFocus() |  
BHasLayoutSnippet | bool ContextMenuCustomLayout.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool ContextMenuCustomLayout.BIsTransparent() |  
BLoadLayout | bool ContextMenuCustomLayout.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void ContextMenuCustomLayout.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool ContextMenuCustomLayout.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool ContextMenuCustomLayout.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool ContextMenuCustomLayout.BScrollParentToFitWhenFocused() |  
Children | unknown ContextMenuCustomLayout.Children() |  
ClearPanelEvent | void ContextMenuCustomLayout.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void ContextMenuCustomLayout.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown ContextMenuCustomLayout.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void ContextMenuCustomLayout.Data( js_raw_arg ) |  
DeleteAsync | void ContextMenuCustomLayout.DeleteAsync( float ) |  
DeleteKeyframes | void ContextMenuCustomLayout.DeleteKeyframes( unknown ) |  
FindChild | unknown ContextMenuCustomLayout.FindChild( cstring ) |  
FindChildInLayoutFile | unknown ContextMenuCustomLayout.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown ContextMenuCustomLayout.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown ContextMenuCustomLayout.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 ContextMenuCustomLayout.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring ContextMenuCustomLayout.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 ContextMenuCustomLayout.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown ContextMenuCustomLayout.GetChild( int32 ) |  
GetChildCount | int32 ContextMenuCustomLayout.GetChildCount() |  
GetChildIndex | int32 ContextMenuCustomLayout.GetChildIndex( unknown ) |  
GetContentsPanel | unknown ContextMenuCustomLayout.GetContentsPanel() |  
GetLayoutFileDefine | cstring ContextMenuCustomLayout.GetLayoutFileDefine( cstring ) |  
GetParent | unknown ContextMenuCustomLayout.GetParent() |  
GetPositionWithinWindow | unknown ContextMenuCustomLayout.GetPositionWithinWindow() |  
IsDraggable | bool ContextMenuCustomLayout.IsDraggable() |  
IsSelected | bool ContextMenuCustomLayout.IsSelected() |  
IsSizeValid | bool ContextMenuCustomLayout.IsSizeValid() |  
LoadLayoutAsync | void ContextMenuCustomLayout.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void ContextMenuCustomLayout.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void ContextMenuCustomLayout.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void ContextMenuCustomLayout.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void ContextMenuCustomLayout.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void ContextMenuCustomLayout.RemoveAndDeleteChildren() |  
RemoveClass | void ContextMenuCustomLayout.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void ContextMenuCustomLayout.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void ContextMenuCustomLayout.ScrollToBottom() |  
ScrollToFitRegion | void ContextMenuCustomLayout.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void ContextMenuCustomLayout.ScrollToLeftEdge() |  
ScrollToRightEdge | void ContextMenuCustomLayout.ScrollToRightEdge() |  
ScrollToTop | void ContextMenuCustomLayout.ScrollToTop() |  
SetAcceptsFocus | void ContextMenuCustomLayout.SetAcceptsFocus( bool ) |  
SetAttributeInt | void ContextMenuCustomLayout.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void ContextMenuCustomLayout.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void ContextMenuCustomLayout.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void ContextMenuCustomLayout.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void ContextMenuCustomLayout.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void ContextMenuCustomLayout.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void ContextMenuCustomLayout.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void ContextMenuCustomLayout.SetDraggable( bool ) |  
SetFocus | bool ContextMenuCustomLayout.SetFocus() |  
SetHasClass | void ContextMenuCustomLayout.SetHasClass( cstring , bool ) |  
SetInputNamespace | void ContextMenuCustomLayout.SetInputNamespace( cstring ) |  
SetPanelEvent | void ContextMenuCustomLayout.SetPanelEvent( js_raw_arg ) |  
SetParent | void ContextMenuCustomLayout.SetParent( unknown ) |  
SetReadyForDisplay | void ContextMenuCustomLayout.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void ContextMenuCustomLayout.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void ContextMenuCustomLayout.SetTopOfInputContext( bool ) |  
SwitchClass | void ContextMenuCustomLayout.SwitchClass( cstring , cstring ) |  
ToggleClass | void ContextMenuCustomLayout.ToggleClass( cstring ) |  
TriggerClass | void ContextMenuCustomLayout.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void ContextMenuCustomLayout.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool ContextMenuCustomLayout.UpdateFocusInContext()


# CSGOAvatarImage

accountid | cstring |   |  
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
steamid | cstring |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGOAvatarImage.AddClass( cstring ) |  
ApplyStyles | void CSGOAvatarImage.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOAvatarImage.BAcceptsFocus() |  
BAcceptsInput | bool CSGOAvatarImage.BAcceptsInput() |  
BAscendantHasClass | bool CSGOAvatarImage.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOAvatarImage.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOAvatarImage.BCreateChildren( cstring ) |  
BHasClass | bool CSGOAvatarImage.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOAvatarImage.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOAvatarImage.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOAvatarImage.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOAvatarImage.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOAvatarImage.BIsTransparent() |  
BLoadLayout | bool CSGOAvatarImage.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOAvatarImage.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOAvatarImage.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOAvatarImage.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOAvatarImage.BScrollParentToFitWhenFocused() |  
Children | unknown CSGOAvatarImage.Children() |  
Clear | void CSGOAvatarImage.Clear() |  
ClearPanelEvent | void CSGOAvatarImage.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOAvatarImage.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGOAvatarImage.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOAvatarImage.Data( js_raw_arg ) |  
DeleteAsync | void CSGOAvatarImage.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOAvatarImage.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOAvatarImage.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOAvatarImage.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOAvatarImage.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOAvatarImage.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOAvatarImage.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOAvatarImage.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOAvatarImage.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOAvatarImage.GetChild( int32 ) |  
GetChildCount | int32 CSGOAvatarImage.GetChildCount() |  
GetChildIndex | int32 CSGOAvatarImage.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOAvatarImage.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOAvatarImage.GetParent() |  
GetPositionWithinWindow | unknown CSGOAvatarImage.GetPositionWithinWindow() |  
IsDraggable | bool CSGOAvatarImage.IsDraggable() |  
IsSelected | bool CSGOAvatarImage.IsSelected() |  
IsSizeValid | bool CSGOAvatarImage.IsSizeValid() |  
LoadLayoutAsync | void CSGOAvatarImage.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOAvatarImage.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOAvatarImage.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOAvatarImage.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOAvatarImage.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOAvatarImage.RemoveAndDeleteChildren() |  
RemoveClass | void CSGOAvatarImage.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOAvatarImage.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOAvatarImage.ScrollToBottom() |  
ScrollToFitRegion | void CSGOAvatarImage.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOAvatarImage.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOAvatarImage.ScrollToRightEdge() |  
ScrollToTop | void CSGOAvatarImage.ScrollToTop() |  
SetAcceptsFocus | void CSGOAvatarImage.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOAvatarImage.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOAvatarImage.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOAvatarImage.SetAttributeUInt32( cstring , uint32 ) |  
SetDefaultImage | void CSGOAvatarImage.SetDefaultImage( cstring ) |  
SetDialogVariable | void CSGOAvatarImage.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOAvatarImage.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOAvatarImage.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOAvatarImage.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOAvatarImage.SetDraggable( bool ) |  
SetFocus | bool CSGOAvatarImage.SetFocus() |  
SetHasClass | void CSGOAvatarImage.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOAvatarImage.SetInputNamespace( cstring ) |  
SetNotifiyAvatarLoaded | void CSGOAvatarImage.SetNotifiyAvatarLoaded( bool ) |  
SetPanelEvent | void CSGOAvatarImage.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOAvatarImage.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOAvatarImage.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOAvatarImage.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOAvatarImage.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGOAvatarImage.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOAvatarImage.ToggleClass( cstring ) |  
TriggerClass | void CSGOAvatarImage.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOAvatarImage.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOAvatarImage.UpdateFocusInContext()


# CSGOBlurTarget

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddBlurPanel | void CSGOBlurTarget.AddBlurPanel( unknown ) |  
AddClass | void CSGOBlurTarget.AddClass( cstring ) |  
ApplyStyles | void CSGOBlurTarget.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOBlurTarget.BAcceptsFocus() |  
BAcceptsInput | bool CSGOBlurTarget.BAcceptsInput() |  
BAscendantHasClass | bool CSGOBlurTarget.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOBlurTarget.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOBlurTarget.BCreateChildren( cstring ) |  
BHasClass | bool CSGOBlurTarget.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOBlurTarget.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOBlurTarget.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOBlurTarget.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOBlurTarget.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOBlurTarget.BIsTransparent() |  
BLoadLayout | bool CSGOBlurTarget.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOBlurTarget.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOBlurTarget.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOBlurTarget.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOBlurTarget.BScrollParentToFitWhenFocused() |  
Children | unknown CSGOBlurTarget.Children() |  
ClearPanelEvent | void CSGOBlurTarget.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOBlurTarget.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGOBlurTarget.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOBlurTarget.Data( js_raw_arg ) |  
DeleteAsync | void CSGOBlurTarget.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOBlurTarget.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOBlurTarget.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOBlurTarget.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOBlurTarget.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOBlurTarget.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOBlurTarget.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOBlurTarget.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOBlurTarget.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOBlurTarget.GetChild( int32 ) |  
GetChildCount | int32 CSGOBlurTarget.GetChildCount() |  
GetChildIndex | int32 CSGOBlurTarget.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOBlurTarget.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOBlurTarget.GetParent() |  
GetPositionWithinWindow | unknown CSGOBlurTarget.GetPositionWithinWindow() |  
IsDraggable | bool CSGOBlurTarget.IsDraggable() |  
IsSelected | bool CSGOBlurTarget.IsSelected() |  
IsSizeValid | bool CSGOBlurTarget.IsSizeValid() |  
LoadLayoutAsync | void CSGOBlurTarget.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOBlurTarget.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOBlurTarget.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOBlurTarget.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOBlurTarget.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOBlurTarget.RemoveAndDeleteChildren() |  
RemoveBlurPanel | void CSGOBlurTarget.RemoveBlurPanel( unknown ) |  
RemoveClass | void CSGOBlurTarget.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOBlurTarget.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOBlurTarget.ScrollToBottom() |  
ScrollToFitRegion | void CSGOBlurTarget.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOBlurTarget.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOBlurTarget.ScrollToRightEdge() |  
ScrollToTop | void CSGOBlurTarget.ScrollToTop() |  
SetAcceptsFocus | void CSGOBlurTarget.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOBlurTarget.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOBlurTarget.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOBlurTarget.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGOBlurTarget.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOBlurTarget.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOBlurTarget.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOBlurTarget.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOBlurTarget.SetDraggable( bool ) |  
SetFocus | bool CSGOBlurTarget.SetFocus() |  
SetHasClass | void CSGOBlurTarget.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOBlurTarget.SetInputNamespace( cstring ) |  
SetPanelEvent | void CSGOBlurTarget.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOBlurTarget.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOBlurTarget.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOBlurTarget.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOBlurTarget.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGOBlurTarget.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOBlurTarget.ToggleClass( cstring ) |  
TriggerClass | void CSGOBlurTarget.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOBlurTarget.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOBlurTarget.UpdateFocusInContext()


# CSGOChat

Property Name | Type | ReadOnly | Description
-- | -- | -- | --
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool |   |  

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGOChat.AddClass( cstring ) |  
ApplyStyles | void CSGOChat.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOChat.BAcceptsFocus() |  
BAcceptsInput | bool CSGOChat.BAcceptsInput() |  
BAscendantHasClass | bool CSGOChat.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOChat.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOChat.BCreateChildren( cstring ) |  
BHasClass | bool CSGOChat.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOChat.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOChat.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOChat.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOChat.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOChat.BIsTransparent() |  
BLoadLayout | bool CSGOChat.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOChat.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOChat.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOChat.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOChat.BScrollParentToFitWhenFocused() |  
Children | unknown CSGOChat.Children() |  
ClearPanelEvent | void CSGOChat.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOChat.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGOChat.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOChat.Data( js_raw_arg ) |  
DeleteAsync | void CSGOChat.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOChat.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOChat.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOChat.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOChat.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOChat.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOChat.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOChat.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOChat.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOChat.GetChild( int32 ) |  
GetChildCount | int32 CSGOChat.GetChildCount() |  
GetChildIndex | int32 CSGOChat.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOChat.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOChat.GetParent() |  
GetPositionWithinWindow | unknown CSGOChat.GetPositionWithinWindow() |  
IsDraggable | bool CSGOChat.IsDraggable() |  
IsSelected | bool CSGOChat.IsSelected() |  
IsSizeValid | bool CSGOChat.IsSizeValid() |  
LoadLayoutAsync | void CSGOChat.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOChat.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOChat.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOChat.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOChat.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOChat.RemoveAndDeleteChildren() |  
RemoveClass | void CSGOChat.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOChat.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOChat.ScrollToBottom() |  
ScrollToFitRegion | void CSGOChat.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOChat.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOChat.ScrollToRightEdge() |  
ScrollToTop | void CSGOChat.ScrollToTop() |  
SetAcceptsFocus | void CSGOChat.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOChat.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOChat.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOChat.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGOChat.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOChat.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOChat.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOChat.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOChat.SetDraggable( bool ) |  
SetFocus | bool CSGOChat.SetFocus() |  
SetHasClass | void CSGOChat.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOChat.SetInputNamespace( cstring ) |  
SetPanelEvent | void CSGOChat.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOChat.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOChat.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOChat.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOChat.SetTopOfInputContext( bool ) |  
SubmitChatText | void CSGOChat.SubmitChatText() |  
SwitchClass | void CSGOChat.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOChat.ToggleClass( cstring ) |  
TriggerClass | void CSGOChat.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOChat.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOChat.UpdateFocusInContext() |  


# CSGOEndOfMatch

Property Name | Type | ReadOnly | Description
-- | -- | -- | --
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGOEndOfMatch.AddClass( cstring ) |  
ApplyStyles | void CSGOEndOfMatch.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOEndOfMatch.BAcceptsFocus() |  
BAcceptsInput | bool CSGOEndOfMatch.BAcceptsInput() |  
BAscendantHasClass | bool CSGOEndOfMatch.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOEndOfMatch.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOEndOfMatch.BCreateChildren( cstring ) |  
BHasClass | bool CSGOEndOfMatch.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOEndOfMatch.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOEndOfMatch.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOEndOfMatch.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOEndOfMatch.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOEndOfMatch.BIsTransparent() |  
BLoadLayout | bool CSGOEndOfMatch.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOEndOfMatch.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOEndOfMatch.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOEndOfMatch.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOEndOfMatch.BScrollParentToFitWhenFocused() |  
Children | unknown CSGOEndOfMatch.Children() |  
ClearPanelEvent | void CSGOEndOfMatch.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOEndOfMatch.ClearPropertyFromCode( unknown ) |  
CloseEndOfMatch | void CSGOEndOfMatch.CloseEndOfMatch() |  
CreateCopyOfCSSKeyframes | unknown CSGOEndOfMatch.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOEndOfMatch.Data( js_raw_arg ) |  
DeleteAsync | void CSGOEndOfMatch.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOEndOfMatch.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOEndOfMatch.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOEndOfMatch.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOEndOfMatch.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOEndOfMatch.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOEndOfMatch.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOEndOfMatch.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOEndOfMatch.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOEndOfMatch.GetChild( int32 ) |  
GetChildCount | int32 CSGOEndOfMatch.GetChildCount() |  
GetChildIndex | int32 CSGOEndOfMatch.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOEndOfMatch.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOEndOfMatch.GetParent() |  
GetPositionWithinWindow | unknown CSGOEndOfMatch.GetPositionWithinWindow() |  
IsDraggable | bool CSGOEndOfMatch.IsDraggable() |  
IsSelected | bool CSGOEndOfMatch.IsSelected() |  
IsSizeValid | bool CSGOEndOfMatch.IsSizeValid() |  
LoadLayoutAsync | void CSGOEndOfMatch.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOEndOfMatch.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOEndOfMatch.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOEndOfMatch.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOEndOfMatch.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOEndOfMatch.RemoveAndDeleteChildren() |  
RemoveClass | void CSGOEndOfMatch.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOEndOfMatch.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOEndOfMatch.ScrollToBottom() |  
ScrollToFitRegion | void CSGOEndOfMatch.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOEndOfMatch.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOEndOfMatch.ScrollToRightEdge() |  
ScrollToTop | void CSGOEndOfMatch.ScrollToTop() |  
SetAcceptsFocus | void CSGOEndOfMatch.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOEndOfMatch.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOEndOfMatch.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOEndOfMatch.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGOEndOfMatch.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOEndOfMatch.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOEndOfMatch.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOEndOfMatch.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOEndOfMatch.SetDraggable( bool ) |  
SetFocus | bool CSGOEndOfMatch.SetFocus() |  
SetHasClass | void CSGOEndOfMatch.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOEndOfMatch.SetInputNamespace( cstring ) |  
SetMouseCapture | void CSGOEndOfMatch.SetMouseCapture( bool ) |  
SetPanelEvent | void CSGOEndOfMatch.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOEndOfMatch.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOEndOfMatch.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOEndOfMatch.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOEndOfMatch.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGOEndOfMatch.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOEndOfMatch.ToggleClass( cstring ) |  
TriggerClass | void CSGOEndOfMatch.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOEndOfMatch.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOEndOfMatch.UpdateFocusInContext()


# CSGOHudFreezePanel

Property Name | Type | ReadOnly | Description
-- | -- | -- | --
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGOHudFreezePanel.AddClass( cstring ) |  
ApplyStyles | void CSGOHudFreezePanel.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOHudFreezePanel.BAcceptsFocus() |  
BAcceptsInput | bool CSGOHudFreezePanel.BAcceptsInput() |  
BAscendantHasClass | bool CSGOHudFreezePanel.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOHudFreezePanel.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOHudFreezePanel.BCreateChildren( cstring ) |  
BHasClass | bool CSGOHudFreezePanel.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOHudFreezePanel.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOHudFreezePanel.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOHudFreezePanel.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOHudFreezePanel.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOHudFreezePanel.BIsTransparent() |  
BLoadLayout | bool CSGOHudFreezePanel.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOHudFreezePanel.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOHudFreezePanel.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOHudFreezePanel.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOHudFreezePanel.BScrollParentToFitWhenFocused() |  
Children | unknown CSGOHudFreezePanel.Children() |  
ClearPanelEvent | void CSGOHudFreezePanel.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOHudFreezePanel.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGOHudFreezePanel.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOHudFreezePanel.Data( js_raw_arg ) |  
DeleteAsync | void CSGOHudFreezePanel.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOHudFreezePanel.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOHudFreezePanel.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOHudFreezePanel.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOHudFreezePanel.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOHudFreezePanel.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOHudFreezePanel.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOHudFreezePanel.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOHudFreezePanel.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOHudFreezePanel.GetChild( int32 ) |  
GetChildCount | int32 CSGOHudFreezePanel.GetChildCount() |  
GetChildIndex | int32 CSGOHudFreezePanel.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOHudFreezePanel.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOHudFreezePanel.GetParent() |  
GetPositionWithinWindow | unknown CSGOHudFreezePanel.GetPositionWithinWindow() |  
IsDraggable | bool CSGOHudFreezePanel.IsDraggable() |  
IsSelected | bool CSGOHudFreezePanel.IsSelected() |  
IsSizeValid | bool CSGOHudFreezePanel.IsSizeValid() |  
LoadLayoutAsync | void CSGOHudFreezePanel.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOHudFreezePanel.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOHudFreezePanel.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOHudFreezePanel.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOHudFreezePanel.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOHudFreezePanel.RemoveAndDeleteChildren() |  
RemoveClass | void CSGOHudFreezePanel.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOHudFreezePanel.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOHudFreezePanel.ScrollToBottom() |  
ScrollToFitRegion | void CSGOHudFreezePanel.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOHudFreezePanel.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOHudFreezePanel.ScrollToRightEdge() |  
ScrollToTop | void CSGOHudFreezePanel.ScrollToTop() |  
SetAcceptsFocus | void CSGOHudFreezePanel.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOHudFreezePanel.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOHudFreezePanel.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOHudFreezePanel.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGOHudFreezePanel.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOHudFreezePanel.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOHudFreezePanel.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOHudFreezePanel.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOHudFreezePanel.SetDraggable( bool ) |  
SetFocus | bool CSGOHudFreezePanel.SetFocus() |  
SetHasClass | void CSGOHudFreezePanel.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOHudFreezePanel.SetInputNamespace( cstring ) |  
SetPanelEvent | void CSGOHudFreezePanel.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOHudFreezePanel.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOHudFreezePanel.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOHudFreezePanel.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOHudFreezePanel.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGOHudFreezePanel.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOHudFreezePanel.ToggleClass( cstring ) |  
TriggerClass | void CSGOHudFreezePanel.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOHudFreezePanel.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOHudFreezePanel.UpdateFocusInContext()


# CSGOHudMissionPanel

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGOHudMissionPanel.AddClass( cstring ) |  
ApplyStyles | void CSGOHudMissionPanel.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOHudMissionPanel.BAcceptsFocus() |  
BAcceptsInput | bool CSGOHudMissionPanel.BAcceptsInput() |  
BAscendantHasClass | bool CSGOHudMissionPanel.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOHudMissionPanel.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOHudMissionPanel.BCreateChildren( cstring ) |  
BHasClass | bool CSGOHudMissionPanel.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOHudMissionPanel.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOHudMissionPanel.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOHudMissionPanel.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOHudMissionPanel.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOHudMissionPanel.BIsTransparent() |  
BLoadLayout | bool CSGOHudMissionPanel.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOHudMissionPanel.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOHudMissionPanel.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOHudMissionPanel.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOHudMissionPanel.BScrollParentToFitWhenFocused() |  
Children | unknown CSGOHudMissionPanel.Children() |  
ClearPanelEvent | void CSGOHudMissionPanel.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOHudMissionPanel.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGOHudMissionPanel.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOHudMissionPanel.Data( js_raw_arg ) |  
DeleteAsync | void CSGOHudMissionPanel.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOHudMissionPanel.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOHudMissionPanel.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOHudMissionPanel.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOHudMissionPanel.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOHudMissionPanel.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOHudMissionPanel.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOHudMissionPanel.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOHudMissionPanel.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOHudMissionPanel.GetChild( int32 ) |  
GetChildCount | int32 CSGOHudMissionPanel.GetChildCount() |  
GetChildIndex | int32 CSGOHudMissionPanel.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOHudMissionPanel.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOHudMissionPanel.GetParent() |  
GetPositionWithinWindow | unknown CSGOHudMissionPanel.GetPositionWithinWindow() |  
IsDraggable | bool CSGOHudMissionPanel.IsDraggable() |  
IsSelected | bool CSGOHudMissionPanel.IsSelected() |  
IsSizeValid | bool CSGOHudMissionPanel.IsSizeValid() |  
LoadLayoutAsync | void CSGOHudMissionPanel.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOHudMissionPanel.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOHudMissionPanel.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOHudMissionPanel.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOHudMissionPanel.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOHudMissionPanel.RemoveAndDeleteChildren() |  
RemoveClass | void CSGOHudMissionPanel.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOHudMissionPanel.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOHudMissionPanel.ScrollToBottom() |  
ScrollToFitRegion | void CSGOHudMissionPanel.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOHudMissionPanel.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOHudMissionPanel.ScrollToRightEdge() |  
ScrollToTop | void CSGOHudMissionPanel.ScrollToTop() |  
SetAcceptsFocus | void CSGOHudMissionPanel.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOHudMissionPanel.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOHudMissionPanel.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOHudMissionPanel.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGOHudMissionPanel.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOHudMissionPanel.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOHudMissionPanel.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOHudMissionPanel.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOHudMissionPanel.SetDraggable( bool ) |  
SetFocus | bool CSGOHudMissionPanel.SetFocus() |  
SetHasClass | void CSGOHudMissionPanel.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOHudMissionPanel.SetInputNamespace( cstring ) |  
SetPanelEvent | void CSGOHudMissionPanel.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOHudMissionPanel.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOHudMissionPanel.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOHudMissionPanel.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOHudMissionPanel.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGOHudMissionPanel.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOHudMissionPanel.ToggleClass( cstring ) |  
TriggerClass | void CSGOHudMissionPanel.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOHudMissionPanel.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOHudMissionPanel.UpdateFocusInContext()


# CSGOHudWinPanel

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGOHudWinPanel.AddClass( cstring ) |  
ApplyStyles | void CSGOHudWinPanel.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOHudWinPanel.BAcceptsFocus() |  
BAcceptsInput | bool CSGOHudWinPanel.BAcceptsInput() |  
BAscendantHasClass | bool CSGOHudWinPanel.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOHudWinPanel.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOHudWinPanel.BCreateChildren( cstring ) |  
BHasClass | bool CSGOHudWinPanel.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOHudWinPanel.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOHudWinPanel.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOHudWinPanel.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOHudWinPanel.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOHudWinPanel.BIsTransparent() |  
BLoadLayout | bool CSGOHudWinPanel.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOHudWinPanel.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOHudWinPanel.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOHudWinPanel.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOHudWinPanel.BScrollParentToFitWhenFocused() |  
Children | unknown CSGOHudWinPanel.Children() |  
ClearPanelEvent | void CSGOHudWinPanel.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOHudWinPanel.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGOHudWinPanel.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOHudWinPanel.Data( js_raw_arg ) |  
DeleteAsync | void CSGOHudWinPanel.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOHudWinPanel.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOHudWinPanel.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOHudWinPanel.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOHudWinPanel.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOHudWinPanel.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOHudWinPanel.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOHudWinPanel.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOHudWinPanel.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOHudWinPanel.GetChild( int32 ) |  
GetChildCount | int32 CSGOHudWinPanel.GetChildCount() |  
GetChildIndex | int32 CSGOHudWinPanel.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOHudWinPanel.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOHudWinPanel.GetParent() |  
GetPositionWithinWindow | unknown CSGOHudWinPanel.GetPositionWithinWindow() |  
IsDraggable | bool CSGOHudWinPanel.IsDraggable() |  
IsSelected | bool CSGOHudWinPanel.IsSelected() |  
IsSizeValid | bool CSGOHudWinPanel.IsSizeValid() |  
LoadLayoutAsync | void CSGOHudWinPanel.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOHudWinPanel.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOHudWinPanel.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOHudWinPanel.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOHudWinPanel.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOHudWinPanel.RemoveAndDeleteChildren() |  
RemoveClass | void CSGOHudWinPanel.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOHudWinPanel.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOHudWinPanel.ScrollToBottom() |  
ScrollToFitRegion | void CSGOHudWinPanel.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOHudWinPanel.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOHudWinPanel.ScrollToRightEdge() |  
ScrollToTop | void CSGOHudWinPanel.ScrollToTop() |  
SetAcceptsFocus | void CSGOHudWinPanel.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOHudWinPanel.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOHudWinPanel.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOHudWinPanel.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGOHudWinPanel.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOHudWinPanel.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOHudWinPanel.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOHudWinPanel.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOHudWinPanel.SetDraggable( bool ) |  
SetFocus | bool CSGOHudWinPanel.SetFocus() |  
SetHasClass | void CSGOHudWinPanel.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOHudWinPanel.SetInputNamespace( cstring ) |  
SetPanelEvent | void CSGOHudWinPanel.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOHudWinPanel.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOHudWinPanel.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOHudWinPanel.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOHudWinPanel.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGOHudWinPanel.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOHudWinPanel.ToggleClass( cstring ) |  
TriggerClass | void CSGOHudWinPanel.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOHudWinPanel.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOHudWinPanel.UpdateFocusInContext()

# CSGOLoadout

Property Name | Type | ReadOnly | Description
-- | -- | -- | --
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGOLoadout.AddClass( cstring ) |  
ApplyStyles | void CSGOLoadout.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOLoadout.BAcceptsFocus() |  
BAcceptsInput | bool CSGOLoadout.BAcceptsInput() |  
BAscendantHasClass | bool CSGOLoadout.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOLoadout.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOLoadout.BCreateChildren( cstring ) |  
BHasClass | bool CSGOLoadout.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOLoadout.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOLoadout.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOLoadout.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOLoadout.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOLoadout.BIsTransparent() |  
BLoadLayout | bool CSGOLoadout.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOLoadout.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOLoadout.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOLoadout.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOLoadout.BScrollParentToFitWhenFocused() |  
Children | unknown CSGOLoadout.Children() |  
ClearPanelEvent | void CSGOLoadout.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOLoadout.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGOLoadout.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOLoadout.Data( js_raw_arg ) |  
DeleteAsync | void CSGOLoadout.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOLoadout.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOLoadout.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOLoadout.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOLoadout.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOLoadout.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOLoadout.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOLoadout.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOLoadout.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOLoadout.GetChild( int32 ) |  
GetChildCount | int32 CSGOLoadout.GetChildCount() |  
GetChildIndex | int32 CSGOLoadout.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOLoadout.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOLoadout.GetParent() |  
GetPositionWithinWindow | unknown CSGOLoadout.GetPositionWithinWindow() |  
IsDraggable | bool CSGOLoadout.IsDraggable() |  
IsSelected | bool CSGOLoadout.IsSelected() |  
IsSizeValid | bool CSGOLoadout.IsSizeValid() |  
LoadLayoutAsync | void CSGOLoadout.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOLoadout.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOLoadout.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOLoadout.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOLoadout.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOLoadout.RemoveAndDeleteChildren() |  
RemoveClass | void CSGOLoadout.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOLoadout.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOLoadout.ScrollToBottom() |  
ScrollToFitRegion | void CSGOLoadout.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOLoadout.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOLoadout.ScrollToRightEdge() |  
ScrollToTop | void CSGOLoadout.ScrollToTop() |  
SetAcceptsFocus | void CSGOLoadout.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOLoadout.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOLoadout.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOLoadout.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGOLoadout.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOLoadout.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOLoadout.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOLoadout.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOLoadout.SetDraggable( bool ) |  
SetFocus | bool CSGOLoadout.SetFocus() |  
SetHasClass | void CSGOLoadout.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOLoadout.SetInputNamespace( cstring ) |  
SetPanelEvent | void CSGOLoadout.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOLoadout.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOLoadout.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOLoadout.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOLoadout.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGOLoadout.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOLoadout.ToggleClass( cstring ) |  
TriggerClass | void CSGOLoadout.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOLoadout.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOLoadout.UpdateFocusInContext()


# CSGOMainMenu

Property Name | Type | ReadOnly | Description
-- | -- | -- | --
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool |   |  

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGOMainMenu.AddClass( cstring ) |  
ApplyStyles | void CSGOMainMenu.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOMainMenu.BAcceptsFocus() |  
BAcceptsInput | bool CSGOMainMenu.BAcceptsInput() |  
BAscendantHasClass | bool CSGOMainMenu.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOMainMenu.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOMainMenu.BCreateChildren( cstring ) |  
BHasClass | bool CSGOMainMenu.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOMainMenu.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOMainMenu.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOMainMenu.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOMainMenu.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOMainMenu.BIsTransparent() |  
BLoadLayout | bool CSGOMainMenu.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOMainMenu.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOMainMenu.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOMainMenu.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOMainMenu.BScrollParentToFitWhenFocused() |  
Children | unknown CSGOMainMenu.Children() |  
ClearPanelEvent | void CSGOMainMenu.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOMainMenu.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGOMainMenu.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOMainMenu.Data( js_raw_arg ) |  
DeleteAsync | void CSGOMainMenu.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOMainMenu.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOMainMenu.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOMainMenu.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOMainMenu.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOMainMenu.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOMainMenu.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOMainMenu.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOMainMenu.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOMainMenu.GetChild( int32 ) |  
GetChildCount | int32 CSGOMainMenu.GetChildCount() |  
GetChildIndex | int32 CSGOMainMenu.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOMainMenu.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOMainMenu.GetParent() |  
GetPositionWithinWindow | unknown CSGOMainMenu.GetPositionWithinWindow() |  
IsDraggable | bool CSGOMainMenu.IsDraggable() |  
IsGotvSpectating | bool CSGOMainMenu.IsGotvSpectating() |  
IsMultiplayer | bool CSGOMainMenu.IsMultiplayer() |  
IsSelected | bool CSGOMainMenu.IsSelected() |  
IsSizeValid | bool CSGOMainMenu.IsSizeValid() |  
IsTraining | bool CSGOMainMenu.IsTraining() |  
LoadLayoutAsync | void CSGOMainMenu.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOMainMenu.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOMainMenu.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOMainMenu.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOMainMenu.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOMainMenu.RemoveAndDeleteChildren() |  
RemoveClass | void CSGOMainMenu.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOMainMenu.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOMainMenu.ScrollToBottom() |  
ScrollToFitRegion | void CSGOMainMenu.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOMainMenu.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOMainMenu.ScrollToRightEdge() |  
ScrollToTop | void CSGOMainMenu.ScrollToTop() |  
SetAcceptsFocus | void CSGOMainMenu.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOMainMenu.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOMainMenu.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOMainMenu.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGOMainMenu.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOMainMenu.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOMainMenu.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOMainMenu.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOMainMenu.SetDraggable( bool ) |  
SetFocus | bool CSGOMainMenu.SetFocus() |  
SetHasClass | void CSGOMainMenu.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOMainMenu.SetInputNamespace( cstring ) |  
SetPanelEvent | void CSGOMainMenu.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOMainMenu.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOMainMenu.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOMainMenu.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOMainMenu.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGOMainMenu.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOMainMenu.ToggleClass( cstring ) |  
TriggerClass | void CSGOMainMenu.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOMainMenu.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOMainMenu.UpdateFocusInContext()

# CSGORadialSelector

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGORadialSelector.AddClass( cstring ) |  
ApplyStyles | void CSGORadialSelector.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGORadialSelector.BAcceptsFocus() |  
BAcceptsInput | bool CSGORadialSelector.BAcceptsInput() |  
BAscendantHasClass | bool CSGORadialSelector.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGORadialSelector.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGORadialSelector.BCreateChildren( cstring ) |  
BHasClass | bool CSGORadialSelector.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGORadialSelector.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGORadialSelector.BHasHoverStyle() |  
BHasKeyFocus | bool CSGORadialSelector.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGORadialSelector.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGORadialSelector.BIsTransparent() |  
BLoadLayout | bool CSGORadialSelector.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGORadialSelector.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGORadialSelector.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGORadialSelector.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGORadialSelector.BScrollParentToFitWhenFocused() |  
Children | unknown CSGORadialSelector.Children() |  
ClearPanelEvent | void CSGORadialSelector.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGORadialSelector.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGORadialSelector.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGORadialSelector.Data( js_raw_arg ) |  
DeleteAsync | void CSGORadialSelector.DeleteAsync( float ) |  
DeleteKeyframes | void CSGORadialSelector.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGORadialSelector.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGORadialSelector.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGORadialSelector.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGORadialSelector.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGORadialSelector.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGORadialSelector.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGORadialSelector.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGORadialSelector.GetChild( int32 ) |  
GetChildCount | int32 CSGORadialSelector.GetChildCount() |  
GetChildIndex | int32 CSGORadialSelector.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGORadialSelector.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGORadialSelector.GetParent() |  
GetPositionWithinWindow | unknown CSGORadialSelector.GetPositionWithinWindow() |  
IsDraggable | bool CSGORadialSelector.IsDraggable() |  
IsSelected | bool CSGORadialSelector.IsSelected() |  
IsSizeValid | bool CSGORadialSelector.IsSizeValid() |  
LoadLayoutAsync | void CSGORadialSelector.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGORadialSelector.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGORadialSelector.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGORadialSelector.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGORadialSelector.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGORadialSelector.RemoveAndDeleteChildren() |  
RemoveClass | void CSGORadialSelector.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGORadialSelector.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGORadialSelector.ScrollToBottom() |  
ScrollToFitRegion | void CSGORadialSelector.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGORadialSelector.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGORadialSelector.ScrollToRightEdge() |  
ScrollToTop | void CSGORadialSelector.ScrollToTop() |  
SetAcceptsFocus | void CSGORadialSelector.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGORadialSelector.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGORadialSelector.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGORadialSelector.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGORadialSelector.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGORadialSelector.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGORadialSelector.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGORadialSelector.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGORadialSelector.SetDraggable( bool ) |  
SetFocus | bool CSGORadialSelector.SetFocus() |  
SetHasClass | void CSGORadialSelector.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGORadialSelector.SetInputNamespace( cstring ) |  
SetPanelEvent | void CSGORadialSelector.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGORadialSelector.SetParent( unknown ) |  
SetReadyForDisplay | void CSGORadialSelector.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGORadialSelector.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGORadialSelector.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGORadialSelector.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGORadialSelector.ToggleClass( cstring ) |  
TriggerClass | void CSGORadialSelector.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGORadialSelector.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGORadialSelector.UpdateFocusInContext()

# CSGOScoreboard

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool


# CSGOTeamSelectMenu

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void CSGOTeamSelectMenu.AddClass( cstring ) |  
ApplyStyles | void CSGOTeamSelectMenu.ApplyStyles( bool ) |  
BAcceptsFocus | bool CSGOTeamSelectMenu.BAcceptsFocus() |  
BAcceptsInput | bool CSGOTeamSelectMenu.BAcceptsInput() |  
BAscendantHasClass | bool CSGOTeamSelectMenu.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool CSGOTeamSelectMenu.BCanSeeInParentScroll() |  
BCreateChildren | bool CSGOTeamSelectMenu.BCreateChildren( cstring ) |  
BHasClass | bool CSGOTeamSelectMenu.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool CSGOTeamSelectMenu.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool CSGOTeamSelectMenu.BHasHoverStyle() |  
BHasKeyFocus | bool CSGOTeamSelectMenu.BHasKeyFocus() |  
BHasLayoutSnippet | bool CSGOTeamSelectMenu.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool CSGOTeamSelectMenu.BIsTransparent() |  
BLoadLayout | bool CSGOTeamSelectMenu.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void CSGOTeamSelectMenu.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool CSGOTeamSelectMenu.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool CSGOTeamSelectMenu.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool CSGOTeamSelectMenu.BScrollParentToFitWhenFocused() |  
BuildDebugPanel | void CSGOTeamSelectMenu.BuildDebugPanel( unknown ) |  
Children | unknown CSGOTeamSelectMenu.Children() |  
ClearPanelEvent | void CSGOTeamSelectMenu.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void CSGOTeamSelectMenu.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown CSGOTeamSelectMenu.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void CSGOTeamSelectMenu.Data( js_raw_arg ) |  
DeleteAsync | void CSGOTeamSelectMenu.DeleteAsync( float ) |  
DeleteKeyframes | void CSGOTeamSelectMenu.DeleteKeyframes( unknown ) |  
FindChild | unknown CSGOTeamSelectMenu.FindChild( cstring ) |  
FindChildInLayoutFile | unknown CSGOTeamSelectMenu.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown CSGOTeamSelectMenu.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown CSGOTeamSelectMenu.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 CSGOTeamSelectMenu.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring CSGOTeamSelectMenu.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 CSGOTeamSelectMenu.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown CSGOTeamSelectMenu.GetChild( int32 ) |  
GetChildCount | int32 CSGOTeamSelectMenu.GetChildCount() |  
GetChildIndex | int32 CSGOTeamSelectMenu.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring CSGOTeamSelectMenu.GetLayoutFileDefine( cstring ) |  
GetParent | unknown CSGOTeamSelectMenu.GetParent() |  
GetPlayerItemCT | cstring CSGOTeamSelectMenu.GetPlayerItemCT() |  
GetPlayerItemTerrorist | cstring CSGOTeamSelectMenu.GetPlayerItemTerrorist() |  
GetPositionWithinWindow | unknown CSGOTeamSelectMenu.GetPositionWithinWindow() |  
GetTeamNumber | int32 CSGOTeamSelectMenu.GetTeamNumber() |  
IsDraggable | bool CSGOTeamSelectMenu.IsDraggable() |  
IsSelected | bool CSGOTeamSelectMenu.IsSelected() |  
IsSizeValid | bool CSGOTeamSelectMenu.IsSizeValid() |  
LoadLayoutAsync | void CSGOTeamSelectMenu.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void CSGOTeamSelectMenu.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void CSGOTeamSelectMenu.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void CSGOTeamSelectMenu.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void CSGOTeamSelectMenu.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void CSGOTeamSelectMenu.RemoveAndDeleteChildren() |  
RemoveClass | void CSGOTeamSelectMenu.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void CSGOTeamSelectMenu.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void CSGOTeamSelectMenu.ScrollToBottom() |  
ScrollToFitRegion | void CSGOTeamSelectMenu.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void CSGOTeamSelectMenu.ScrollToLeftEdge() |  
ScrollToRightEdge | void CSGOTeamSelectMenu.ScrollToRightEdge() |  
ScrollToTop | void CSGOTeamSelectMenu.ScrollToTop() |  
SetAcceptsFocus | void CSGOTeamSelectMenu.SetAcceptsFocus( bool ) |  
SetAttributeInt | void CSGOTeamSelectMenu.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void CSGOTeamSelectMenu.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void CSGOTeamSelectMenu.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void CSGOTeamSelectMenu.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void CSGOTeamSelectMenu.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void CSGOTeamSelectMenu.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void CSGOTeamSelectMenu.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void CSGOTeamSelectMenu.SetDraggable( bool ) |  
SetFocus | bool CSGOTeamSelectMenu.SetFocus() |  
SetHasClass | void CSGOTeamSelectMenu.SetHasClass( cstring , bool ) |  
SetInputNamespace | void CSGOTeamSelectMenu.SetInputNamespace( cstring ) |  
SetPanelEvent | void CSGOTeamSelectMenu.SetPanelEvent( js_raw_arg ) |  
SetParent | void CSGOTeamSelectMenu.SetParent( unknown ) |  
SetReadyForDisplay | void CSGOTeamSelectMenu.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void CSGOTeamSelectMenu.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void CSGOTeamSelectMenu.SetTopOfInputContext( bool ) |  
SwitchClass | void CSGOTeamSelectMenu.SwitchClass( cstring , cstring ) |  
ToggleClass | void CSGOTeamSelectMenu.ToggleClass( cstring ) |  
TriggerClass | void CSGOTeamSelectMenu.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void CSGOTeamSelectMenu.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool CSGOTeamSelectMenu.UpdateFocusInContext()


# DataGraphAPI

Method Name | Signature | Description
-- | -- | --
ActionSwitchGraphAtIndex | void DataGraphAPI.ActionSwitchGraphAtIndex( js_raw_arg ) |  
GetGraphColor | void DataGraphAPI.GetGraphColor( js_raw_arg ) |  
GetGraphIdByIndex | void DataGraphAPI.GetGraphIdByIndex( js_raw_arg ) |  
GetGraphMax | void DataGraphAPI.GetGraphMax( js_raw_arg ) |  
GetGraphMin | void DataGraphAPI.GetGraphMin( js_raw_arg ) |  
GetGraphName | void DataGraphAPI.GetGraphName( js_raw_arg ) |  
GetGraphPointsCount | void DataGraphAPI.GetGraphPointsCount( js_raw_arg ) |  
GetGraphPointValue | void DataGraphAPI.GetGraphPointValue( js_raw_arg ) |  
GetGraphsCount | void DataGraphAPI.GetGraphsCount( js_raw_arg ) |  
GetGraphsVersion | void DataGraphAPI.GetGraphsVersion( js_raw_arg )


# DeepStatsAPI

Method Name | Signature | Description
-- | -- | --
ForceRefresh | void DeepStatsAPI.ForceRefresh() | Restart data gathering after a timeout
GetDataForRangeJS | void DeepStatsAPI.GetDataForRangeJS( js_raw_arg ) | Get match stats between now and a given number of days in the past. Return value indicates if this data is incomplete.
GetDeepStatsStartTime | uint32 DeepStatsAPI.GetDeepStatsStartTime() | Get the timestamp of the earliest time deepstats will query for ('all time').
GetLastCachedMatchJS | void DeepStatsAPI.GetLastCachedMatchJS( js_raw_arg ) | Get last match on cache. Return value is null or last match.
GetMatchTypeString | cstring DeepStatsAPI.GetMatchTypeString( uint32 Match ) | return match type as string.
GetRelativeTimeStringForTimestamp | cstring DeepStatsAPI.GetRelativeTimeStringForTimestamp( uint32 ) | Get a relative time string given a timestamp
GetXUIDByAccountID | cstring DeepStatsAPI.GetXUIDByAccountID( int32 User ID ) | Convert AccountID into XUID
MapIDToString | cstring DeepStatsAPI.MapIDToString( int32 Matchmaking Map ID ) | Get mapname string from matchmaking ID used by deepstats.
MatchIDToLocalTime | uint32 DeepStatsAPI.MatchIDToLocalTime( uint64 Match ID ) | Get timestamp in local time for a match.


# DelayLoadPanel

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AddClass | void DelayLoadPanel.AddClass( cstring ) |  
ApplyStyles | void DelayLoadPanel.ApplyStyles( bool ) |  
BAcceptsFocus | bool DelayLoadPanel.BAcceptsFocus() |  
BAcceptsInput | bool DelayLoadPanel.BAcceptsInput() |  
BAscendantHasClass | bool DelayLoadPanel.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool DelayLoadPanel.BCanSeeInParentScroll() |  
BCreateChildren | bool DelayLoadPanel.BCreateChildren( cstring ) |  
BHasClass | bool DelayLoadPanel.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool DelayLoadPanel.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool DelayLoadPanel.BHasHoverStyle() |  
BHasKeyFocus | bool DelayLoadPanel.BHasKeyFocus() |  
BHasLayoutSnippet | bool DelayLoadPanel.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool DelayLoadPanel.BIsTransparent() |  
BLoadLayout | bool DelayLoadPanel.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void DelayLoadPanel.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool DelayLoadPanel.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool DelayLoadPanel.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool DelayLoadPanel.BScrollParentToFitWhenFocused() |  
Children | unknown DelayLoadPanel.Children() |  
ClearPanelEvent | void DelayLoadPanel.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void DelayLoadPanel.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown DelayLoadPanel.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void DelayLoadPanel.Data( js_raw_arg ) |  
DeleteAsync | void DelayLoadPanel.DeleteAsync( float ) |  
DeleteKeyframes | void DelayLoadPanel.DeleteKeyframes( unknown ) |  
FindChild | unknown DelayLoadPanel.FindChild( cstring ) |  
FindChildInLayoutFile | unknown DelayLoadPanel.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown DelayLoadPanel.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown DelayLoadPanel.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 DelayLoadPanel.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring DelayLoadPanel.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 DelayLoadPanel.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown DelayLoadPanel.GetChild( int32 ) |  
GetChildCount | int32 DelayLoadPanel.GetChildCount() |  
GetChildIndex | int32 DelayLoadPanel.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring DelayLoadPanel.GetLayoutFileDefine( cstring ) |  
GetParent | unknown DelayLoadPanel.GetParent() |  
GetPositionWithinWindow | unknown DelayLoadPanel.GetPositionWithinWindow() |  
IsDraggable | bool DelayLoadPanel.IsDraggable() |  
IsSelected | bool DelayLoadPanel.IsSelected() |  
IsSizeValid | bool DelayLoadPanel.IsSizeValid() |  
ListenForClassAdded | void DelayLoadPanel.ListenForClassAdded( cstring ) |  
ListenForClassRemoved | void DelayLoadPanel.ListenForClassRemoved( cstring ) |  
ListenForScrollIntoView | void DelayLoadPanel.ListenForScrollIntoView() |  
LoadLayoutAsync | void DelayLoadPanel.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void DelayLoadPanel.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void DelayLoadPanel.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void DelayLoadPanel.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void DelayLoadPanel.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void DelayLoadPanel.RemoveAndDeleteChildren() |  
RemoveClass | void DelayLoadPanel.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void DelayLoadPanel.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void DelayLoadPanel.ScrollToBottom() |  
ScrollToFitRegion | void DelayLoadPanel.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void DelayLoadPanel.ScrollToLeftEdge() |  
ScrollToRightEdge | void DelayLoadPanel.ScrollToRightEdge() |  
ScrollToTop | void DelayLoadPanel.ScrollToTop() |  
SetAcceptsFocus | void DelayLoadPanel.SetAcceptsFocus( bool ) |  
SetAttributeInt | void DelayLoadPanel.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void DelayLoadPanel.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void DelayLoadPanel.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void DelayLoadPanel.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void DelayLoadPanel.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void DelayLoadPanel.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void DelayLoadPanel.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void DelayLoadPanel.SetDraggable( bool ) |  
SetFocus | bool DelayLoadPanel.SetFocus() |  
SetHasClass | void DelayLoadPanel.SetHasClass( cstring , bool ) |  
SetInputNamespace | void DelayLoadPanel.SetInputNamespace( cstring ) |  
SetLoadFunction | void DelayLoadPanel.SetLoadFunction( unknown ) |  
SetPanelEvent | void DelayLoadPanel.SetPanelEvent( js_raw_arg ) |  
SetParent | void DelayLoadPanel.SetParent( unknown ) |  
SetReadyForDisplay | void DelayLoadPanel.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void DelayLoadPanel.SetScrollParentToFitWhenFocused( bool ) |  
SetTopOfInputContext | void DelayLoadPanel.SetTopOfInputContext( bool ) |  
SetUnloadFunction | void DelayLoadPanel.SetUnloadFunction( unknown ) |  
SwitchClass | void DelayLoadPanel.SwitchClass( cstring , cstring ) |  
ToggleClass | void DelayLoadPanel.ToggleClass( cstring ) |  
TriggerClass | void DelayLoadPanel.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void DelayLoadPanel.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool DelayLoadPanel.UpdateFocusInContext()


# DropDown

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool

Method Name | Signature | Description
-- | -- | --
AccessDropDownMenu | unknown DropDown.AccessDropDownMenu() |  
AddClass | void DropDown.AddClass( cstring ) |  
AddOption | void DropDown.AddOption( unknown ) |  
ApplyStyles | void DropDown.ApplyStyles( bool ) |  
BAcceptsFocus | bool DropDown.BAcceptsFocus() |  
BAcceptsInput | bool DropDown.BAcceptsInput() |  
BAscendantHasClass | bool DropDown.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool DropDown.BCanSeeInParentScroll() |  
BCreateChildren | bool DropDown.BCreateChildren( cstring ) |  
BHasClass | bool DropDown.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool DropDown.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool DropDown.BHasHoverStyle() |  
BHasKeyFocus | bool DropDown.BHasKeyFocus() |  
BHasLayoutSnippet | bool DropDown.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool DropDown.BIsTransparent() |  
BLoadLayout | bool DropDown.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void DropDown.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool DropDown.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool DropDown.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool DropDown.BScrollParentToFitWhenFocused() |  
Children | unknown DropDown.Children() |  
ClearPanelEvent | void DropDown.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void DropDown.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown DropDown.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void DropDown.Data( js_raw_arg ) |  
DeleteAsync | void DropDown.DeleteAsync( float ) |  
DeleteKeyframes | void DropDown.DeleteKeyframes( unknown ) |  
FindChild | unknown DropDown.FindChild( cstring ) |  
FindChildInLayoutFile | unknown DropDown.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown DropDown.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown DropDown.FindChildTraverse( cstring ) |  
FindDropDownMenuChild | unknown DropDown.FindDropDownMenuChild( cstring ) |  
GetAttributeInt | int32 DropDown.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring DropDown.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 DropDown.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown DropDown.GetChild( int32 ) |  
GetChildCount | int32 DropDown.GetChildCount() |  
GetChildIndex | int32 DropDown.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring DropDown.GetLayoutFileDefine( cstring ) |  
GetParent | unknown DropDown.GetParent() |  
GetPositionWithinWindow | unknown DropDown.GetPositionWithinWindow() |  
GetSelected | unknown DropDown.GetSelected() |  
HasOption | bool DropDown.HasOption( cstring ) |  
IsDraggable | bool DropDown.IsDraggable() |  
IsSelected | bool DropDown.IsSelected() |  
IsSizeValid | bool DropDown.IsSizeValid() |  
LoadLayoutAsync | void DropDown.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void DropDown.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void DropDown.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void DropDown.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void DropDown.RegisterForReadyEvents( bool ) |  
RemoveAllOptions | void DropDown.RemoveAllOptions() |  
RemoveAndDeleteChildren | void DropDown.RemoveAndDeleteChildren() |  
RemoveClass | void DropDown.RemoveClass( cstring ) |  
RemoveOption | void DropDown.RemoveOption( cstring ) |  
ScrollParentToMakePanelFit | void DropDown.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void DropDown.ScrollToBottom() |  
ScrollToFitRegion | void DropDown.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void DropDown.ScrollToLeftEdge() |  
ScrollToRightEdge | void DropDown.ScrollToRightEdge() |  
ScrollToTop | void DropDown.ScrollToTop() |  
SetAcceptsFocus | void DropDown.SetAcceptsFocus( bool ) |  
SetAttributeInt | void DropDown.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void DropDown.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void DropDown.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void DropDown.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void DropDown.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void DropDown.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void DropDown.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void DropDown.SetDraggable( bool ) |  
SetFocus | bool DropDown.SetFocus() |  
SetHasClass | void DropDown.SetHasClass( cstring , bool ) |  
SetInputNamespace | void DropDown.SetInputNamespace( cstring ) |  
SetPanelEvent | void DropDown.SetPanelEvent( js_raw_arg ) |  
SetParent | void DropDown.SetParent( unknown ) |  
SetReadyForDisplay | void DropDown.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void DropDown.SetScrollParentToFitWhenFocused( bool ) |  
SetSelected | void DropDown.SetSelected( cstring ) |  
SetSelectedIndex | void DropDown.SetSelectedIndex( int32 ) |  
SetTopOfInputContext | void DropDown.SetTopOfInputContext( bool ) |  
SwitchClass | void DropDown.SwitchClass( cstring , cstring ) |  
ToggleClass | void DropDown.ToggleClass( cstring ) |  
TriggerClass | void DropDown.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void DropDown.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool DropDown.UpdateFocusInContext()


# EmbeddedStreamAPI

Method Name | Signature | Description
-- | -- | --
GetAudioVolume | void EmbeddedStreamAPI.GetAudioVolume( js_raw_arg ) |  
GetStreamEventVenueID | void EmbeddedStreamAPI.GetStreamEventVenueID( js_raw_arg ) |  
GetStreamExternalLinkTypes | void EmbeddedStreamAPI.GetStreamExternalLinkTypes( js_raw_arg ) |  
GetStreamFeedSourceURL | void EmbeddedStreamAPI.GetStreamFeedSourceURL( js_raw_arg ) |  
IsVideoPlaying | void EmbeddedStreamAPI.IsVideoPlaying( js_raw_arg ) |  
OpenStreamInExternalBrowser | void EmbeddedStreamAPI.OpenStreamInExternalBrowser( js_raw_arg ) |  
PanoramaFinishRequest | void EmbeddedStreamAPI.PanoramaFinishRequest( js_raw_arg ) |  
PanoramaJSAlert | void EmbeddedStreamAPI.PanoramaJSAlert( js_raw_arg ) |  
SetAudioVolume | void EmbeddedStreamAPI.SetAudioVolume( js_raw_arg )


# FantasyAPI

ComputeProPlayerMatchFantasyScore | void FantasyAPI.ComputeProPlayerMatchFantasyScore( js_raw_arg ) |  
GetMyFantasyTeamAtIndexPicks | void FantasyAPI.GetMyFantasyTeamAtIndexPicks( js_raw_arg ) |  
GetMyFantasyTeamAtIndexSectionID | void FantasyAPI.GetMyFantasyTeamAtIndexSectionID( js_raw_arg ) |  
GetMyFantasyTeamIndexForSectionID | void FantasyAPI.GetMyFantasyTeamIndexForSectionID( js_raw_arg ) |  
GetMyFantasyTeamsCount | void FantasyAPI.GetMyFantasyTeamsCount( js_raw_arg ) |  
GetMyFantasyTeamTrophyItemID | void FantasyAPI.GetMyFantasyTeamTrophyItemID( js_raw_arg ) |  
SetMyFantasyTeamPicksForSectionID | void FantasyAPI.SetMyFantasyTeamPicksForSectionID( js_raw_arg )


# Frame

Property Name | Type | ReadOnly | Description
-- | -- | -- | --
activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool |   |  

Method Name | Signature | Description
-- | -- | --
AddClass | void Frame.AddClass( cstring ) |  
ApplyStyles | void Frame.ApplyStyles( bool ) |  
BAcceptsFocus | bool Frame.BAcceptsFocus() |  
BAcceptsInput | bool Frame.BAcceptsInput() |  
BAscendantHasClass | bool Frame.BAscendantHasClass( cstring ) |  
BCanSeeInParentScroll | bool Frame.BCanSeeInParentScroll() |  
BCreateChildren | bool Frame.BCreateChildren( cstring ) |  
BHasClass | bool Frame.BHasClass( cstring ) |  
BHasDescendantKeyFocus | bool Frame.BHasDescendantKeyFocus() |  
BHasHoverStyle | bool Frame.BHasHoverStyle() |  
BHasKeyFocus | bool Frame.BHasKeyFocus() |  
BHasLayoutSnippet | bool Frame.BHasLayoutSnippet( cstring ) |  
BIsTransparent | bool Frame.BIsTransparent() |  
BLoadLayout | bool Frame.BLoadLayout( cstring , bool , bool ) |  
BLoadLayoutFromString | void Frame.BLoadLayoutFromString( js_raw_arg ) |  
BLoadLayoutSnippet | bool Frame.BLoadLayoutSnippet( cstring ) |  
BReadyForDisplay | bool Frame.BReadyForDisplay() |  
BScrollParentToFitWhenFocused | bool Frame.BScrollParentToFitWhenFocused() |  
Children | unknown Frame.Children() |  
ClearPanelEvent | void Frame.ClearPanelEvent( cstring ) |  
ClearPropertyFromCode | void Frame.ClearPropertyFromCode( unknown ) |  
CreateCopyOfCSSKeyframes | unknown Frame.CreateCopyOfCSSKeyframes( cstring ) |  
Data | void Frame.Data( js_raw_arg ) |  
DeleteAsync | void Frame.DeleteAsync( float ) |  
DeleteKeyframes | void Frame.DeleteKeyframes( unknown ) |  
FindChild | unknown Frame.FindChild( cstring ) |  
FindChildInLayoutFile | unknown Frame.FindChildInLayoutFile( cstring ) |  
FindChildrenWithClassTraverse | unknown Frame.FindChildrenWithClassTraverse( cstring ) |  
FindChildTraverse | unknown Frame.FindChildTraverse( cstring ) |  
GetAttributeInt | int32 Frame.GetAttributeInt( cstring , int32 ) |  
GetAttributeString | cstring Frame.GetAttributeString( cstring , cstring ) |  
GetAttributeUInt32 | uint32 Frame.GetAttributeUInt32( cstring , uint32 ) |  
GetChild | unknown Frame.GetChild( int32 ) |  
GetChildCount | int32 Frame.GetChildCount() |  
GetChildIndex | int32 Frame.GetChildIndex( unknown ) |  
GetLayoutFileDefine | cstring Frame.GetLayoutFileDefine( cstring ) |  
GetParent | unknown Frame.GetParent() |  
GetPositionWithinWindow | unknown Frame.GetPositionWithinWindow() |  
IsDraggable | bool Frame.IsDraggable() |  
IsSelected | bool Frame.IsSelected() |  
IsSizeValid | bool Frame.IsSizeValid() |  
LoadLayoutAsync | void Frame.LoadLayoutAsync( cstring , bool , bool ) |  
LoadLayoutFromStringAsync | void Frame.LoadLayoutFromStringAsync( cstring , bool , bool ) |  
MoveChildAfter | void Frame.MoveChildAfter( unknown , unknown ) |  
MoveChildBefore | void Frame.MoveChildBefore( unknown , unknown ) |  
RegisterForReadyEvents | void Frame.RegisterForReadyEvents( bool ) |  
RemoveAndDeleteChildren | void Frame.RemoveAndDeleteChildren() |  
RemoveClass | void Frame.RemoveClass( cstring ) |  
ScrollParentToMakePanelFit | void Frame.ScrollParentToMakePanelFit( unknown , bool ) |  
ScrollToBottom | void Frame.ScrollToBottom() |  
ScrollToFitRegion | void Frame.ScrollToFitRegion( float , float , float , float , unknown , bool , bool ) |  
ScrollToLeftEdge | void Frame.ScrollToLeftEdge() |  
ScrollToRightEdge | void Frame.ScrollToRightEdge() |  
ScrollToTop | void Frame.ScrollToTop() |  
SetAcceptsFocus | void Frame.SetAcceptsFocus( bool ) |  
SetAttributeInt | void Frame.SetAttributeInt( cstring , int32 ) |  
SetAttributeString | void Frame.SetAttributeString( cstring , cstring ) |  
SetAttributeUInt32 | void Frame.SetAttributeUInt32( cstring , uint32 ) |  
SetDialogVariable | void Frame.SetDialogVariable( cstring , cstring ) |  
SetDialogVariableInt | void Frame.SetDialogVariableInt( cstring , int32 ) |  
SetDialogVariableTime | void Frame.SetDialogVariableTime( cstring , int64 ) |  
SetDisableFocusOnMouseDown | void Frame.SetDisableFocusOnMouseDown( bool ) |  
SetDraggable | void Frame.SetDraggable( bool ) |  
SetFocus | bool Frame.SetFocus() |  
SetHasClass | void Frame.SetHasClass( cstring , bool ) |  
SetInputNamespace | void Frame.SetInputNamespace( cstring ) |  
SetPanelEvent | void Frame.SetPanelEvent( js_raw_arg ) |  
SetParent | void Frame.SetParent( unknown ) |  
SetReadyForDisplay | void Frame.SetReadyForDisplay( bool ) |  
SetScrollParentToFitWhenFocused | void Frame.SetScrollParentToFitWhenFocused( bool ) |  
SetSnippet | void Frame.SetSnippet( cstring ) |  
SetSource | void Frame.SetSource( cstring ) |  
SetTopOfInputContext | void Frame.SetTopOfInputContext( bool ) |  
SwitchClass | void Frame.SwitchClass( cstring , cstring ) |  
ToggleClass | void Frame.ToggleClass( cstring ) |  
TriggerClass | void Frame.TriggerClass( cstring ) |  
UpdateCurrentAnimationKeyframes | void Frame.UpdateCurrentAnimationKeyframes( unknown ) |  
UpdateFocusInContext | bool Frame.UpdateFocusInContext()


# FriendsListAPI

Method Name | Signature | Description
-- | -- | --
ActionInviteFriend | void FriendsListAPI.ActionInviteFriend( cstring xuid, cstring additionalFlag ) |  
ActionJoinFriendSession | void FriendsListAPI.ActionJoinFriendSession( cstring xuid ) |  
ActionWatchFriendSession | void FriendsListAPI.ActionWatchFriendSession( cstring xuid ) |  
GetCount | int32 FriendsListAPI.GetCount() |  
GetFriendClanId | int32 FriendsListAPI.GetFriendClanId( cstring xuid ) |  
GetFriendClanName | cstring FriendsListAPI.GetFriendClanName( cstring xuid ) |  
GetFriendClanTag | cstring FriendsListAPI.GetFriendClanTag( cstring xuid ) |  
GetFriendCommendations | int32 FriendsListAPI.GetFriendCommendations( cstring xuid, cstring type ) |  
GetFriendCompetitiveRank | int32 FriendsListAPI.GetFriendCompetitiveRank( cstring xuid, cstring ) |  
GetFriendCompetitiveRankType | cstring FriendsListAPI.GetFriendCompetitiveRankType( cstring xuid ) |  
GetFriendCompetitiveWins | int32 FriendsListAPI.GetFriendCompetitiveWins( cstring xuid, cstring ) |  
GetFriendDisplayItemDefByIndex | uint16 FriendsListAPI.GetFriendDisplayItemDefByIndex( cstring xuid, int32 idx ) |  
GetFriendDisplayItemDefCount | int32 FriendsListAPI.GetFriendDisplayItemDefCount( cstring xuid ) |  
GetFriendDisplayItemDefFeatured | uint16 FriendsListAPI.GetFriendDisplayItemDefFeatured( cstring xuid ) |  
GetFriendIsVacBanned | bool FriendsListAPI.GetFriendIsVacBanned( cstring xuid ) |  
GetFriendLevel | int32 FriendsListAPI.GetFriendLevel( cstring xuid ) |  
GetFriendMedalRankByType | int32 FriendsListAPI.GetFriendMedalRankByType( cstring xuid, cstring type ) |  
GetFriendName | cstring FriendsListAPI.GetFriendName( cstring xuid ) |  
GetFriendOfficialTeamFlag | cstring FriendsListAPI.GetFriendOfficialTeamFlag( cstring xuid ) |  
GetFriendOfficialTeamName | cstring FriendsListAPI.GetFriendOfficialTeamName( cstring xuid ) |  
GetFriendOfficialTeamTag | cstring FriendsListAPI.GetFriendOfficialTeamTag( cstring xuid ) |  
GetFriendPrimeEligible | bool FriendsListAPI.GetFriendPrimeEligible( cstring xuid ) |  
GetFriendRelationship | cstring FriendsListAPI.GetFriendRelationship( cstring xuid ) | Returns "none", "friend", "friend_request_received", "friend_request_sent", "suggested"
GetFriendRequestsCount | int32 FriendsListAPI.GetFriendRequestsCount() |  
GetFriendRequestsNotificationNumber | int32 FriendsListAPI.GetFriendRequestsNotificationNumber() |  
GetFriendRequestsXuidByIdx | cstring FriendsListAPI.GetFriendRequestsXuidByIdx( int32 idx ) |  
GetFriendStatus | cstring FriendsListAPI.GetFriendStatus( cstring xuid ) |  
GetFriendStatusBucket | cstring FriendsListAPI.GetFriendStatusBucket( cstring xuid ) |  
GetFriendXp | int32 FriendsListAPI.GetFriendXp( cstring xuid ) |  
GetPlayerCount | int32 FriendsListAPI.GetPlayerCount( cstring team ) | valid team values: "t", "ct"
GetXuidByIndex | cstring FriendsListAPI.GetXuidByIndex( int32 idx ) |  
GetXuidFromFriendCode | cstring FriendsListAPI.GetXuidFromFriendCode( cstring codestring ) |  
IsFriendInvited | bool FriendsListAPI.IsFriendInvited( cstring xuid ) |  
IsFriendJoinable | bool FriendsListAPI.IsFriendJoinable( cstring xuid ) |  
IsFriendPlayingCSGO | bool FriendsListAPI.IsFriendPlayingCSGO( cstring xuid ) |  
IsFriendWatchable | bool FriendsListAPI.IsFriendWatchable( cstring xuid ) |  
IsGameInWarmup | bool FriendsListAPI.IsGameInWarmup() |  
IsGamePaused | bool FriendsListAPI.IsGamePaused() |  
IsLocalPlayerPlayingMatch | bool FriendsListAPI.IsLocalPlayerPlayingMatch() |  
IsSelectedPlayerMuted | bool FriendsListAPI.IsSelectedPlayerMuted( cstring xuid ) |  
RequestFriendProfileUpdateFromScript | void FriendsListAPI.RequestFriendProfileUpdateFromScript( cstring xuid ) |  
ToggleMute | void FriendsListAPI.ToggleMute( cstring xuid )


# GameInterfaceAPI

Method Name | Signature | Description
-- | -- | --
ConsoleCommand | void GameInterfaceAPI.ConsoleCommand( js_raw_arg ) |  
GetEngineSoundSystemsRunning | void GameInterfaceAPI.GetEngineSoundSystemsRunning( js_raw_arg ) |  
GetMouseEnableBindingName | void GameInterfaceAPI.GetMouseEnableBindingName( js_raw_arg ) |  
GetSettingString | void GameInterfaceAPI.GetSettingString( js_raw_arg ) |  
HasCommandLineParm | void GameInterfaceAPI.HasCommandLineParm( js_raw_arg ) |  
SetSettingString | void GameInterfaceAPI.SetSettingString( js_raw_arg )


# GameStateAPI

Method Name | Signature | Description
-- | -- | --
ArePlayersEnemies | bool GameStateAPI.ArePlayersEnemies( cstring XUID1, cstring XUID2 ) |  
AreTeamsPlayingSwitchedSides | bool GameStateAPI.AreTeamsPlayingSwitchedSides() |  
AreTeamsPlayingSwitchedSidesInRound | bool GameStateAPI.AreTeamsPlayingSwitchedSidesInRound( int32 round ) |  
GetAccoladeLocalizationString | cstring GameStateAPI.GetAccoladeLocalizationString( int32 ) |  
GetActiveQuestID | int32 GameStateAPI.GetActiveQuestID() | Quest ID sent by server. 0 if no valid quest.
GetAllPlayersMatchDataJSO | void GameStateAPI.GetAllPlayersMatchDataJSO( js_raw_arg ) |  
GetAssociatedTeamNumber | int32 GameStateAPI.GetAssociatedTeamNumber( cstring XUID ) |  
GetCharacterDefaultCheerByXuid | cstring GameStateAPI.GetCharacterDefaultCheerByXuid( cstring XUID ) | get the cheer string for the model used by player
GetCoachingTeamNumber | int32 GameStateAPI.GetCoachingTeamNumber( cstring XUID ) |  
GetCommendationTokensAvailable | int32 GameStateAPI.GetCommendationTokensAvailable() |  
GetCooperativePlayerTeamName | cstring GameStateAPI.GetCooperativePlayerTeamName() |  
GetCrosshairCode | cstring GameStateAPI.GetCrosshairCode( cstring XUID ) |  
GetCSGOGameUIStateName | cstring GameStateAPI.GetCSGOGameUIStateName() |  
GetGameModeImagePath | cstring GameStateAPI.GetGameModeImagePath() |  
GetGameModeInternalName | cstring GameStateAPI.GetGameModeInternalName( bool bool bUseSkirmishName ) |  
GetGameModeName | cstring GameStateAPI.GetGameModeName( bool bool bUseSkirmishName ) |  
GetHudPlayerXuid | cstring GameStateAPI.GetHudPlayerXuid() |  
GetKickTargets | void GameStateAPI.GetKickTargets( js_raw_arg ) | Get array of objects representing kickable players for display in a popup.
GetLocalOrInEyePlayerXuid | cstring GameStateAPI.GetLocalOrInEyePlayerXuid() |  
GetLocalPlayerXuid | cstring GameStateAPI.GetLocalPlayerXuid() |  
GetMapBSPName | cstring GameStateAPI.GetMapBSPName() | Returns the name of the bsp file eg 'de_dust2'
GetMapDisplayNameToken | cstring GameStateAPI.GetMapDisplayNameToken( cstring string ) | Return a loc token for the given short map name (eg 'de_dust2').
GetMapName | cstring GameStateAPI.GetMapName() |  
GetMapsInCurrentMapGroup | cstring GameStateAPI.GetMapsInCurrentMapGroup() | Return a comma delimited list of short mapnames (eg 'de_dust2, de_inferno, 123123/de_workshopmap') in the currently playing map group (returns null if not in game).
GetMapsInMapGroup | cstring GameStateAPI.GetMapsInMapGroup( cstring string ) | Return a comma delimited list of short mapnames (eg 'de_dust2, de_inferno, 123123/de_workshopmap') in the given map group.
GetMatchEndWinDataJSO | void GameStateAPI.GetMatchEndWinDataJSO( js_raw_arg ) |  
GetMyCommendationsJSOForUser | void GameStateAPI.GetMyCommendationsJSOForUser( js_raw_arg ) | XUID
GetPlayerActiveCoinRank | int32 GameStateAPI.GetPlayerActiveCoinRank( cstring XUID ) |  
GetPlayerActiveWeaponItemId | cstring GameStateAPI.GetPlayerActiveWeaponItemId( cstring XUID ) |  
GetPlayerAssists | int32 GameStateAPI.GetPlayerAssists( cstring XUID ) |  
GetPlayerCharacterItemID | cstring GameStateAPI.GetPlayerCharacterItemID( cstring XUID ) | get the cheer string for the model used by player
GetPlayerClanTag | cstring GameStateAPI.GetPlayerClanTag( cstring XUID ) |  
GetPlayerColor | cstring GameStateAPI.GetPlayerColor( cstring XUID ) |  
GetPlayerCommendsFriendly | int32 GameStateAPI.GetPlayerCommendsFriendly( cstring XUID ) |  
GetPlayerCommendsLeader | int32 GameStateAPI.GetPlayerCommendsLeader( cstring XUID ) |  
GetPlayerCommendsTeacher | int32 GameStateAPI.GetPlayerCommendsTeacher( cstring XUID ) |  
GetPlayerCompetitiveRanking | int32 GameStateAPI.GetPlayerCompetitiveRanking( cstring XUID ) |  
GetPlayerCompetitiveWins | int32 GameStateAPI.GetPlayerCompetitiveWins( cstring XUID ) |  
GetPlayerDataJSO | void GameStateAPI.GetPlayerDataJSO( js_raw_arg ) |  
GetPlayerDeaths | int32 GameStateAPI.GetPlayerDeaths( cstring XUID ) |  
GetPlayerDisplayFlairItem | cstring GameStateAPI.GetPlayerDisplayFlairItem( cstring XUID ) |  
GetPlayerGungameLevel | int32 GameStateAPI.GetPlayerGungameLevel( cstring XUID ) |  
GetPlayerIndex | int32 GameStateAPI.GetPlayerIndex( cstring XUID ) |  
GetPlayerKills | int32 GameStateAPI.GetPlayerKills( cstring XUID ) |  
GetPlayerLifetime | int32 GameStateAPI.GetPlayerLifetime( cstring XUID ) |  
GetPlayerModel | cstring GameStateAPI.GetPlayerModel( cstring ) |  
GetPlayerMoney | int32 GameStateAPI.GetPlayerMoney( cstring XUID ) |  
GetPlayerMVPs | int32 GameStateAPI.GetPlayerMVPs( cstring XUID ) |  
GetPlayerName | cstring GameStateAPI.GetPlayerName( cstring XUID ) |  
GetPlayerNameSafe | cstring GameStateAPI.GetPlayerNameSafe( cstring XUID ) | Deprecated, use GetPlayerName() instead
GetPlayerNameWithNoHTMLEscapes | cstring GameStateAPI.GetPlayerNameWithNoHTMLEscapes( cstring XUID ) | Don't use this, set html=true on your label and use GetPlayerName()
GetPlayerPing | int32 GameStateAPI.GetPlayerPing( cstring XUID ) |  
GetPlayerScore | int32 GameStateAPI.GetPlayerScore( cstring XUID ) |  
GetPlayerStatus | int32 GameStateAPI.GetPlayerStatus( cstring XUID ) |  
GetPlayerTeamName | cstring GameStateAPI.GetPlayerTeamName( cstring XUID ) |  
GetPlayerTeamNumber | int32 GameStateAPI.GetPlayerTeamNumber( cstring XUID ) |  
GetPlayerVoiceVolume | float GameStateAPI.GetPlayerVoiceVolume( cstring XUID ) |  
GetPlayerXpLevel | int32 GameStateAPI.GetPlayerXpLevel( cstring XUID ) |  
GetPlayerXuidFromUserID | cstring GameStateAPI.GetPlayerXuidFromUserID( int32 UserID ) |  
GetPlayerXuidStringFromEntIndex | cstring GameStateAPI.GetPlayerXuidStringFromEntIndex( int32 EntIndex ) |  
GetScoreDataJSO | void GameStateAPI.GetScoreDataJSO( js_raw_arg ) |  
GetServerName | cstring GameStateAPI.GetServerName() |  
GetSurvivalTimeUntilNextWave | float GameStateAPI.GetSurvivalTimeUntilNextWave() |  
GetTeamClanName | cstring GameStateAPI.GetTeamClanName( cstring strTeamName ) |  
GetTeamFlagImagePath | cstring GameStateAPI.GetTeamFlagImagePath( cstring strTeamName ) |  
GetTeamGungameLeaderXuid | cstring GameStateAPI.GetTeamGungameLeaderXuid( cstring strTeamName ) |  
GetTeamLivingPlayerCount | int32 GameStateAPI.GetTeamLivingPlayerCount( cstring strTeamName ) |  
GetTeamLogoImagePath | cstring GameStateAPI.GetTeamLogoImagePath( cstring strTeamName ) |  
GetTeamNextRoundLossBonus | int32 GameStateAPI.GetTeamNextRoundLossBonus( cstring strTeamName ) |  
GetTeamTotalPlayerCount | int32 GameStateAPI.GetTeamTotalPlayerCount( cstring strTeamName ) |  
GetTimeDataJSO | void GameStateAPI.GetTimeDataJSO( js_raw_arg ) |  
GetTournamentEventStage | cstring GameStateAPI.GetTournamentEventStage() |  
GetViewerCount | int32 GameStateAPI.GetViewerCount() |  
HasCommunicationAbuseMute | bool GameStateAPI.HasCommunicationAbuseMute( cstring XUID ) |  
HasHalfTime | bool GameStateAPI.HasHalfTime() |  
IsConnectedOrConnectingToServer | bool GameStateAPI.IsConnectedOrConnectingToServer() |  
IsDemoOrHltv | bool GameStateAPI.IsDemoOrHltv() |  
IsEndMatchMapVoteEnabled | bool GameStateAPI.IsEndMatchMapVoteEnabled() | If we should show map vote at end of match
IsFakePlayer | bool GameStateAPI.IsFakePlayer( cstring XUID ) |  
IsHLTVAutodirectorOn | bool GameStateAPI.IsHLTVAutodirectorOn() |  
IsLatched | bool GameStateAPI.IsLatched() | Is gamestate data currently latched and not updating (e.g. end-of-match)
IsLocalPlayerHLTV | bool GameStateAPI.IsLocalPlayerHLTV() |  
IsLocalPlayerPlayingMatch | bool GameStateAPI.IsLocalPlayerPlayingMatch() |  
IsLocalPlayerWatchingOwnDemo | bool GameStateAPI.IsLocalPlayerWatchingOwnDemo() |  
IsPlayerAlive | bool GameStateAPI.IsPlayerAlive( cstring XUID ) |  
IsPlayerConnected | bool GameStateAPI.IsPlayerConnected( cstring XUID ) |  
IsQueuedMatchmaking | bool GameStateAPI.IsQueuedMatchmaking() | Return true if this match was entered
IsQueuedMatchmakingMode_Team | bool GameStateAPI.IsQueuedMatchmakingMode_Team() |  
IsReportCategoryEnabledForSelectedPlayer | bool GameStateAPI.IsReportCategoryEnabledForSelectedPlayer( cstring XUID, cstring Category ) |  
IsSelectedPlayerMuted | bool GameStateAPI.IsSelectedPlayerMuted( cstring XUID ) |  
IsXuidValid | bool GameStateAPI.IsXuidValid( cstring XUID ) |  
QueryServersForCommendation | bool GameStateAPI.QueryServersForCommendation( cstring XUID ) |  
SetCasterControlsUI | void GameStateAPI.SetCasterControlsUI( int32 int nAccountID ) |  
SetCasterControlsXray | void GameStateAPI.SetCasterControlsXray( int32 int nAccountID ) |  
SetCasterIsCameraman | void GameStateAPI.SetCasterIsCameraman( int32 int nAccountID ) |  
SetCasterIsHeard | void GameStateAPI.SetCasterIsHeard( int32 int nAccountID ) |  
SetPlayerVoiceVolume | void GameStateAPI.SetPlayerVoiceVolume( cstring XUID value, float ) |  
ShouldShowHudElements | bool GameStateAPI.ShouldShowHudElements() |  
SubmitCommendation | void GameStateAPI.SubmitCommendation( cstring XUID, cstring CommendationString ) |  
SubmitPlayerReport | void GameStateAPI.SubmitPlayerReport( cstring XUID, cstring Category ) |  
SubmitServerReport | void GameStateAPI.SubmitServerReport( cstring Category ) |  
ToggleMute | void GameStateAPI.ToggleMute( cstring XUID )


# GameTypesAPI

Method Name | Signature | Description
-- | -- | --
GetActiveSeasionCodeName | void GameTypesAPI.GetActiveSeasionCodeName( js_raw_arg ) |  
GetActiveSeasionIndexValue | void GameTypesAPI.GetActiveSeasionIndexValue( js_raw_arg ) |  
GetConfig | void GameTypesAPI.GetConfig( js_raw_arg ) | Get JS Object clone of the GameModes.txt config file. Used for accessing current game modes and their options, maplists, etc.
GetCurrentSkirmishId | void GameTypesAPI.GetCurrentSkirmishId( js_raw_arg ) |  
GetCustomBotDifficulty | void GameTypesAPI.GetCustomBotDifficulty( js_raw_arg ) |  
GetFriendlyMapName | void GameTypesAPI.GetFriendlyMapName( js_raw_arg ) |  
GetGameModeAttribute | void GameTypesAPI.GetGameModeAttribute( js_raw_arg ) |  
GetGameModeFromInts | void GameTypesAPI.GetGameModeFromInts( js_raw_arg ) |  
GetGameModeType | void GameTypesAPI.GetGameModeType( js_raw_arg ) |  
GetGameTypeAttribute | void GameTypesAPI.GetGameTypeAttribute( js_raw_arg ) |  
GetMapAttribute | void GameTypesAPI.GetMapAttribute( js_raw_arg ) |  
GetMapByMapGroupAndIndex | void GameTypesAPI.GetMapByMapGroupAndIndex( js_raw_arg ) |  
GetMapGroupAttribute | void GameTypesAPI.GetMapGroupAttribute( js_raw_arg ) |  
GetMapGroupAttributeSubKeys | void GameTypesAPI.GetMapGroupAttributeSubKeys( js_raw_arg ) |  
GetMapGroupByGameTypeModePlayIndex | void GameTypesAPI.GetMapGroupByGameTypeModePlayIndex( js_raw_arg ) |  
GetMapGroupsCountByGameTypeModePlay | void GameTypesAPI.GetMapGroupsCountByGameTypeModePlay( js_raw_arg ) |  
GetMapsCountByMapGroup | void GameTypesAPI.GetMapsCountByMapGroup( js_raw_arg ) |  
GetRankTypeFromGameMode | void GameTypesAPI.GetRankTypeFromGameMode( js_raw_arg ) |  
GetSkirmishDesc | void GameTypesAPI.GetSkirmishDesc( js_raw_arg ) |  
GetSkirmishDetails | void GameTypesAPI.GetSkirmishDetails( js_raw_arg ) |  
GetSkirmishGameMode | void GameTypesAPI.GetSkirmishGameMode( js_raw_arg ) |  
GetSkirmishIdFromInternalName | void GameTypesAPI.GetSkirmishIdFromInternalName( js_raw_arg ) |  
GetSkirmishInternalName | void GameTypesAPI.GetSkirmishInternalName( js_raw_arg ) |  
GetSkirmishName | void GameTypesAPI.GetSkirmishName( js_raw_arg ) |  
GetSkirmishRules | void GameTypesAPI.GetSkirmishRules( js_raw_arg ) |  
GetSkrimishIcon | void GameTypesAPI.GetSkrimishIcon( js_raw_arg ) |  
SetCustomBotDifficulty | void GameTypesAPI.SetCustomBotDifficulty( js_raw_arg ) |  


# GlobalGameAPI

Method Name | Signature | Description
-- | -- | --
Commit | void GlobalGameAPI.Commit( js_raw_arg ) |  
GetGlobalPoints | void GlobalGameAPI.GetGlobalPoints( js_raw_arg ) |  
GetState | void GlobalGameAPI.GetState( js_raw_arg )


# HTML

activationenabled | bool |   |  
actuallayoutheight | float | X |  
actuallayoutwidth | float | X |  
actualuiscale_x | float | X |  
actualuiscale_y | float | X |  
actualxoffset | float | X |  
actualyoffset | float | X |  
checked | bool |   |  
contentheight | float | X |  
contentwidth | float | X |  
defaultfocus | cstring |   |  
desiredlayoutheight | float | X |  
desiredlayoutwidth | float | X |  
enabled | bool |   |  
hittest | bool |   |  
hittestchildren | bool |   |  
id | cstring | X |  
inputnamespace | cstring |   |  
layoutfile | cstring | X |  
paneltype | cstring | X |  
rememberchildfocus | bool |   |  
scrolloffset_x | float | X |  
scrolloffset_y | float | X |  
selectionpos_x | float |   |  
selectionpos_y | float |   |  
style | unknown | X |  
tabindex | float |   |  
visible | bool


To complete
