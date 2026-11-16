This page covers everything related to testing public-side-specific functionality.

> [!IMPORTANT]
> Make sure to continuously update this page as development progresses and track known issues to make sure they do not return.

# Regression Testing Plan

This section outlines actions to take to verify that new changes haven't broken anything. It is usually sufficient to check these things in the editor, but when creating a new build, these checks should be done on the build.

> [!IMPORTANT]
> When testing, start from the build's starting scene. 

## General

### UI

#### Toggle UI
- [ ]

#### Help Popup 

- When open: 
  - [ ] All input except back and help input disabled
    - [ ] Back button works
    - [ ] Back input works
    - [ ] Help button works
    - [ ] Help input works
  - [ ] Whale is paused
  - [ ] Back closes popup
- After closing:
  - [ ] Paused
  - [ ] Input enabled
- [ ] If viewer popup is open, closing the help popup will only close the help popup. Pressing back again should close the viewer popup.

#### Viewer Popup

- [ ] Images from `/Private/` are displayed
- [ ] Back closes popup

#### Feedback

- Toggle UI button updates
  - [ ] After clicking button
  - [ ] After input

#### Telemetry

- [ ] Properly updating
<!-- -------------------------------------------------------- --> 

## Playback Scenes

### Controls

- All controls work as outlined in the help popup
  - [ ] Camera 1 (orbit) 
  - [ ] Camera 2 (free)
  - [ ] Camera 3 (POV)
- Controls displayed match camera
  - [ ] Camera 1 (orbit) 
  - [ ] Camera 2 (free)
  - [ ] Camera 3 (POV)

### UI

#### Feedback

- Feedback works for all controls
  - [ ] Camera buttons
  - [ ] Pause/play button

#### Scrubber

#### Help Popup 

- Controls displayed match camera
  - [ ] Camera 1 (orbit) 
  - [ ] Camera 2 (free) 
  - [ ] Camera 3 (POV) 

## Free Swim Scenes  

### Whale

- [ ] If the whale is above water, ensure that diving back into the water occurs
- [ ] Speed decreases

### Controls

- All controls work as outlined in the help popup
  - [ ] First-person camera
  - [ ] Third-person camera 
  - [ ] Auto camera (orbit)
- Controls displayed match camera
  - [ ] First-person camera 
  - [ ] Third-person camera
  - [ ] Auto camera (orbit)

### UI

#### Help Popup 

- [ ] Controls displayed match camera
  - [ ] First-person camera 
  - [ ] Third-person camera
