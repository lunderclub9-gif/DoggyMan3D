# DRAGONFALL — pre-release implementation checklist

This checklist separates the documentation rebrand from changes that must be made and tested in the Unity Editor. Do not announce a commercial release until the required items below are complete.

## Unity identity and presentation

- [x] Set Player > Product Name to DRAGONFALL in the shared Unity PlayerSettings asset (all build targets use this project setting).
- [ ] Set the developer/company display name to the publisher's chosen legal or trading name.
- [ ] Create and apply an original game icon and splash-screen artwork.
- [ ] Replace the title screen, menu logo, loading screens, pause screen and end screens.
- [ ] Search all scenes, prefabs, ScriptableObjects, localization/text assets and scripts for the old game title and replace only player-facing branding.
- [ ] Update Windows executable/build folder names and application metadata.
- [ ] Preserve gameplay, six-level progression, scenes, prefabs, controls, inventory, cinematics and save/load behavior.
- [ ] Keep Unity .meta files and serialized references intact.

## Verification

- [ ] Open the project in the documented Unity editor version without import errors.
- [ ] Confirm every enabled build scene exists and opens.
- [ ] Play through all six levels and verify transitions, gates, enemies, traps and the final encounter.
- [ ] Verify health, stamina, inventory and controls.
- [ ] Verify new-game, save and load behavior, including an existing save.
- [ ] Build a Windows player and test on a clean Windows machine.
- [ ] Confirm the game launches and plays fully offline.
- [ ] Check that no upstream developer branding remains in the player-facing experience, while retaining legally required attribution and notices.

## Commercial asset clearance — blocking requirement

- [ ] Inventory every model, texture, animation, audio file, font, plugin and package included in the build.
- [ ] Record the source and exact license/permission for each item.
- [ ] Confirm commercial use, modification and redistribution are allowed for each shipped asset.
- [ ] Obtain written permission or replace any asset whose commercial rights cannot be demonstrated.
- [ ] Retain the original MIT copyright and permission notice for covered source code.
- [ ] Do not imply that the MIT license covers third-party assets; it does not.

## Steam release readiness

- [ ] Confirm the DRAGONFALL name and branding are available for commercial use; perform trademark clearance.
- [ ] Prepare original capsule art, screenshots, trailer, description, tags and system requirements.
- [ ] Prepare a tested Windows build and an installation/uninstallation test.
- [ ] Complete the Steamworks onboarding, tax and payment details, store review and release requirements.
- [ ] Publish only after all licensing, build and store checks pass.

## Current status

The Unity Player Product Name was changed to DRAGONFALL in ProjectSettings.asset. This is not a complete visual rebrand: title/menu artwork, splash logos, publisher metadata, platform application identifiers, in-game text and executable output still require review and testing in the matching Unity Editor.
