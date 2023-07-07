# Getting Started

CS:GO panorama is made of the following languages:
- XML
- CSS
- JS

## XML
Panorama uses regular [XML](https://www.w3resource.com/xml/xml.php)

## CSS
Panorama uses regular CSS with few differences

See supported properties [here](https://developer.valvesoftware.com/wiki/CSGO_Panorama_CSS_Properties)

## JS
Panorama uses a custom version of JS with a mix of regular, custom features and jQuery like syntax.

### Importing JS files in XML
Panorama allow you to import JS file directly from XML using the `<scripts><scripts/>` `<include>` balises

e.g.
```js
<scripts>
    <include src="file://{resources}/scripts/file.js" />
</scripts>
```

### Writting JS in XML
You can also writte JS directly inside XML using the `<script></script>` balise

e.g.
```js
<script>
    $.Msg('Hello, world!');
</script>
```

Note that both import and inline scripts have to be placed _before_ any Panel

# Panels
Panels are the building blocks of any Panorama UI. (In web terms, a Panel is basically an HTML element.) Everything you see in a Panorama UI - labels, images, buttons - is a Panel.

# Finding element

You can get element like web querySelector using jQuery like syntax `$( '#elementId' )`

Note that you can only find an element with this way using it's id.

# Creating element dynamically

Panorama API allow you to create elements dynamically from JS with the core API `CreatePanel` method.

Usage: `CreatePanel(element: String, parent: Element, ''?to define, parameters: Object )`

e.g. 
```js
$.CreatePanel( 'Label', parent, '', { style:'color:#558927;', text: 'Label, with text and class properties, created dynamically from js.' } );
```

# Debugging

There are currently 2 ways to debug panorama:
- Using panorama debugger (Ported by shqke)
- Logging inside JS

## Panorama debugger
![image](https://github.com/ArezDesign/Parabellum-doc/assets/97396830/bb7975a9-aaa9-4db0-800f-cddd866d4688)

You can toggle panorama debugger using the `pb_panorama_toggledebugger` console command.

As you may notice it, focus between game and panorama is weird.

As a workaround here is the method to use it correctly:
- Open console and enter `pb_panorama_toggledebugger`
- Come back to CS:GO main window and close console
- Open main meu using ``Esc`` key
- Go back to inspector, click inspect and select anything on CS:GO main window

You can now explore XML tree and view CSS.

Note that you can only modify CSS and not XML.

## JS logging

You can log JS String and variables using core API `Msg` method.

Usage: `Msg(args: String, var...)` with many args as needed

e.g.
```js
$.Msg('Player xuid: ', localPlayerId)
```

# Events
Panorama provides some defaults events that you can listen or emit but you can also create your own.

Dump the list with `dump_panorama_events` command or see the list [here](https://developer.valvesoftware.com/wiki/CSGO_Panorama_Events)

## Listening to event
You can listen event using the `RegisterEventHandler` method

Usage `RegisterEventHandler(event: String, Unkown to define, function)`

e.g.
```js
$.RegisterEventHandler( 'ReadyForDisplay', m_SettingsSearchTextEntry, _OnReadyForDisplay );
```

Note that there is also `RegisterForUnhandledEven` method which works same but only register a handler for an event that is not otherwise handled.



## Emitting event
You can emit event using the `DispatchEvent` method

Usage `DispatchEvent(event: String, args...)`

e.g. 
```js
$.DispatchEvent( 'PlaySoundEffect', 'UIPanorama.sidemenu_select', 'MOUSE' );
```

Note that there is also `DispatchEventAsync` method which wortks same? but dispatch an event to occur later

## Creating custom event
You can create custom event using the `DefineEvent` method

WIP

# Hidding / removing element

You can remove element removing it from XLM.

However with some specials elements used by the game to dispay datas, game will crashes if they are missing

[error img]

As a workaround you can use 2 ways for hide it:
- Using element `visible` property
- Using CSS `visibility` property

## `visible`
This property define if an element is visible or not

Usage: `element.visibility: Bool = true | false`

## `visibilty`
This css property define visibility of an element

Usage: `visibility: visible | collapse`

`visible` Element is visible and included in panel layout
`collapse` Element is not visible and not included in panel layout

# Polling
It can happend that you want fetch some datas for panorama but theses are not ready.

As a solution you can use polling with recursive function and `Schedule` method

The `Schedule` method call a function atfer a given delay in seconds?

Usage: `$.Schedule(dealay: float | int, function)`

Here is an example of how to wait for data

```js
var localPlayerId;

function getLocalPlayerId() {
  localPlayerId = GameStateAPI.GetLocalPlayerXuid();

  if( localPlayerId == '' || localPlayerId == null) {
    $.Schedule(1, getLocalPlayerId);
  }
}
```