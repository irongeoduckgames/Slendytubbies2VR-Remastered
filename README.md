# Baseplate

A blank VR baseplate with Gorilla Tag style arm locomotion. VR only: open the page over https in the headset's browser and press Enter VR.

- Push off the ground and walls with your hands to move.
- Right stick turns. A or X goes back to the start.

Everything is in `index.html`; there is no build step (three.js loads from a CDN). The movement settings are in the `T` object near the top of the script.
Add objects with `box(...)` and `cyl(...)` under "The baseplate"; they are solid and climbable automatically.

## Credits

Player model: [Tinky Tank (Slendytubbies 2)](https://sketchfab.com/3d-models/tinky-tankslendytubbies-2-913c355f8c5046e48f49a9ba8f11df72) by [MatiasH290](https://sketchfab.com/matias029), licensed under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/).
