# Getting Started

CS:GO panorama is made of the following languages:
- XML
- CSS
- JS

# Finding element

You can get element like web querySelector using jQuery like syntax ``$( '#elementId' )``

Note that you can only find an element with this way using it's id.

# Creating element dynamically

Panorama API allow you to create elements dynamically from JS with the core API ``CreatePanel`` method.

Usage: ``CreatePanel(element: String, parent: Element, ''?to define, parameters: Object )``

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