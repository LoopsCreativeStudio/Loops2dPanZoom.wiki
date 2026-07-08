Loops 2D Pan/Zoom lets you offset and zoom the viewport to inspect detail, the way Maya’s « 2D Pan/Zoom » does, but unlike Maya, it isn’t a screen-space image offset. It drives the viewport’s real camera (rotation + FOV in perspective, translation + ortho zoom in orthographic), so selection, the transform gizmo, and Control Rig controls all stay in sync with what’s on screen.

<img width="1028" height="576" alt="image" src="https://github.com/user-attachments/assets/d77a62c5-0190-4f94-817b-ac1af301009b" />
