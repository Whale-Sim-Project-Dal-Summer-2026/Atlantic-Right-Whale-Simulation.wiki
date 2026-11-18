This page covers everything related to testing public-side-specific functionality.

> [!IMPORTANT]
> Make sure to continuously update this page as development progresses and track known issues to make sure they do not return.

# Regression Testing

This section outlines things to check to verify that new changes haven't broken anything. It is usually sufficient to check these in the editor, but when creating a new build, these checks should be done on the build.

> [!IMPORTANT]
> When testing, start from the build's starting scene. 

## General

### UI

#### Toggle UI

- On hide UI:
  - Input still works
    - [ ] Scenarios input
    - [ ] Help popup input
    - [ ] Cameras input
  - [ ] Viewer popup works
- [ ] Toggle UI button image updates
- Popup interactions: 
  - [ ] Showing popup should be closed on hide UI
  - [ ] Showing popup should not be reopened on show UI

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

#### Telemetry

- [ ] Properly updating

#### Tutorial

- [ ] Simulation paused until input 

#### Idle Mode

- [ ] Idle mode entered
- On idle:
  - [ ] All UI hidden
  - [ ] Facts cycling
  - [ ] Playing
  - [ ] Input enabled if disabled before idle mode
- Leaving idle: 
  - [ ] UI showing
    - [ ] Even if hidden before entering idle
  - [ ] Any popups open before idle mode should be closed
  - [ ] Playing 
    - [ ] Even if paused upon entering idle
- Help popup interaction: 
  - [ ] Enter idle mode correctly when help popup is open
  - [ ] Leave idle mode properly when help popup was open
- [ ] Don't go idle during tutorials

#### Fun facts

- [ ] Fun facts cycling
- [ ] Clicking fun facts loads next fact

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

#### Toggle UI

- Scrubber 
  - [ ] Still showing
  - [ ] Input working

#### Scrubber

- Buttons work
  - [ ] Cameras
  - [ ] Pause/play
  - [ ] Reset
- [ ] Reset works
  - [ ] On pause
- Feedback works
  - [ ] Camera buttons
  - [ ] Pause/play button
- End of playback behaviour correct
  - [ ] Paused
  - [ ] Pause/play button disabled
  - [ ] Bar at 100%
  - [ ] Help popup works properly
  - [ ] Toggle UI works properly

#### Help Popup 

- Controls displayed match camera
  - [ ] Camera 1 (orbit) 
  - [ ] Camera 2 (free) 
  - [ ] Camera 3 (POV) 

#### Idle Mode

- [ ] Idle mode entered at end of playback
- [ ] Playback loops

<!-- -------------------------------------------------------- --> 

## Free Swim Scenes  

### Whale

- [ ] If the whale is above water, ensure that diving back into the water occurs
- [ ] Speed decreases
- [ ] Reset works

### Controls

- All controls work as outlined in the help popup
  - [ ] Camera 1 (orbit) 
  - [ ] Camera 3 (POV)
- Controls displayed match camera
  - [ ] Camera 1 (orbit) 
  - [ ] Camera 3 (POV)
- [ ] Camera 2 (free) disabled

### UI

#### Help Popup 

- Controls displayed match camera
  - [ ] Camera 1 (orbit) 
  - [ ] Camera 3 (POV)