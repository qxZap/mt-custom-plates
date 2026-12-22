# Custom Plates

Plugin that puts real text on number plate attachments.

The plates are normal attachments from More Attachments, so you fit and move them with the game's own tools. The meshes come with their own artwork, so this plugin covers each one with a blank in your plate colour and adds the lettering on both faces.

Everything is set per car in Tuning, under License Plate: a template, up to nine characters, text and plate colours, a border, a band, and the text's size, height and position. The design is stored on the car, so other players who have the plugin see it; players without it see the plain attachment. A plate light can be off, on with the engine, or always on.

## Install

Needs [Plugin Loader](https://github.com/qxZap/mt-plugin-loader) (`version.dll`) in
`MotorTown\Binaries\Win64\`, and More Attachments for the plates. Put `mt_plugin_CustomPlates.dll` in `MotorTown\Binaries\Win64\plugins\`.

The released download also has the pak with the in-game panel's widgets (`/Game/QXPanel`).

Works on Motor Town 0.7.21.

## Build

`build.bat` (MSVC 2022, x64) writes `out\mt_plugin_CustomPlates.dll`.
