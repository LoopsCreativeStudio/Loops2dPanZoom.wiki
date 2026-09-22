<img width="500" height="500" alt="Loops2DPanZoom_profil" src="https://github.com/user-attachments/assets/31c88e91-fc6a-414c-bbf7-4ba0558d72e7" />

Maya-style 2D Pan/Zoom for the Unreal editor viewport.

## VERSION 1.8.0

## OVERVIEW

Loops2DPanZoom drives the viewport's camera non-destructively to pan/zoom in place, similar to Maya's 2D Pan/Zoom, keeping selection, gizmos, and Control Rig in sync (at the cost of slight perspective distortion at large values). It can also auto-lock the camera onto the selected Control Rig control and follow sequencer camera cuts.

<img width="514" height="288" alt="image" src="https://github.com/user-attachments/assets/32d4e07d-3733-4343-a516-0d91138052a5" />

## INSTALLATION

1. Copy the Loops2DPanZoom/ folder into YourProject/Plugins/.
1. In Unreal, go to Edit > Plugins and make sure « Loops 2D Pan/Zoom » is enabled.

<img width="616" height="84" alt="image" src="https://github.com/user-attachments/assets/c4a9acff-c96e-4247-9e0b-36262388b09c" />

## Shortcut preferences

In **Editor Preferences > Keyboard Shortcuts > Loops 2D Pan/Zoom**, customize hotkeys for toggling
and resetting pan and zoom. Defaults to either `\` or `/`. Every other shortcut listed below,
the numpad pan and zoom steps, the 100% toggle and the Control Rig lock is rebindable in the same
place.

**Editor Preferences > Plugins > Loops 2D Pan/Zoom > Animation Mode Only** is
on by default. Outside Animation Mode these shortcuts pass through to Unreal,
including its backslash preview mesh and Shift+backslash cycle commands.

## USAGE

### Toggle

Click the 2D Pan/Zoom button in the viewport toolbar, or press /. The toolbar button acts on, and gives keyboard focus to, the specific viewport it belongs to, so shortcuts work immediately without needing to click inside the viewport first.

### Shortcuts

\ | Toggle 2D Pan/Zoom on the active viewport
-- | --
Shift + \ | Reset to 100% zoom, no pan
\ + Middle-Mouse | Pan (tilts the camera in place)
\ + Right-Mouse | Zoom (drag right to zoom in)
Numpad 4/6/8/2 | Pan left / right / up / down, one step at a time
Numpad + / Numpad - | Zoom in / out, one step at a time
Numpad * | Toggle zoom + pan between their current values and 100%
Numpad . | Lock & Follow the camera to the selected Control Rig control

All shortcuts work regardless of the active editor mode (Select, Landscape, Rig Editing, etc.), and pan/zoom state is stored independently per viewport, so one panel can stay zoomed in while another shows the normal view.

Holding `\` and dragging enables 2D Pan/Zoom automatically; tapping `\`
(without using the mouse) toggles between the original and adjusted view.
`Alt` + mouse is left to normal Unreal navigation.

<img width="514" height="288" alt="image" src="https://github.com/user-attachments/assets/6994027f-5ca0-4760-841a-05fbdf3ed021" />

### Live Camera-Cut Following

Pan/zoom also **follows Sequencer's live camera cut**: if the shot changes or
the camera moves while pan/zoom is enabled, the base view updates
continuously and the offset stays layered on top, including while the
viewport is locked to Camera Cuts.

### Lock & Follow the camera to the selected Control Rig control

<img width="514" height="288" alt="Loops2DPanZoom_006" src="https://github.com/user-attachments/assets/cc7773ae-9563-49a3-b91b-ec3e1c8b68d5" />


### On-Screen HUD

* While pan/zoom is active on a Level Editor viewport, a small always-on-top overlay appears in the corner:

A minimap-style rectangle: an outer frame for the original framing, and an inner one showing where the current crop sits within it.
The crop rectangle is a visual aid, not a precise measurement: it approximates the offset from FOV/ortho zoom and doesn’t account for aspect ratio.

## LIMITATIONS

* Not mathematically identical to Maya: zooming via FOV changes perspective compression, and panning via rotation introduces slight edge distortion at large angles. Barely noticeable for moderate use.
* Past Unreal’s FOV floor (5), zoom switches to dollying the camera forward instead of narrowing the FOV further, trading pure parallax-free zoom for extra range.