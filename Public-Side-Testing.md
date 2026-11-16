This page covers everything related to testing public-side-specific functionality.

# Regression Testing Plan

This section outlines actions to take to verify that new changes haven't broken anything. It is usually sufficient to check these things in the editor, but when creating a new build, these checks should be done on the build.

> [!IMPORTANT]
> Make sure when testing, the build's starting scene is the starting point. 

> [!NOTE]
> Checkboxes are static here but they are included in case one wants to download the page and use them elsewhere.

## General

### UI
#### Help Popup 

- [ ] When open: 
  - [ ] All input except back and help input disabled
  - [ ] Whale is paused
  - [ ] Back closes popup
- [ ] After closing:
  - [ ] Whale is still paused
  - [ ] Input enabled
- [ ] Interaction with viewer popup:
  - [ ] If viewer popup is open, closing the help popup will only close the help popup


#### Viewer Popup



## Playback Scenes

### Controls

- [ ] All controls work as outlined in the help popup
  - [ ] Camera 1 (orbit) controls work as intended
  - [ ] Camera 2 (free) controls work as intended
  - [ ] Camera 3 (POV) controls work as intended

### UI

#### Scrubber

#### Help Popup 

- [ ] Ensure controls displayed match camera
  - [ ] Camera 1 (orbit) 
  - [ ] Camera 2 (free) 
  - [ ] Camera 3 (POV) 

## Free Swim Scenes  

### Whale

- [ ] If the whale is above water, ensure that diving back into the water occurs
- [ ] Ensure speed decreases

### Controls

- [ ] Make sure all controls work as outlined in the help popup
  - [ ] First-person camera controls work as intended
  - [ ] Third-person camera controls work as intended

### UI

#### Help Popup 

- [ ] Ensure controls displayed match camera
  - [ ] First-person camera 
  - [ ] Third-person camera
