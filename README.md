# Night Relay

A VR horror game with Gorilla Tag style arm locomotion. VR only: open the page over https in the headset's browser and press Enter VR.

Find 8 glowing valves around the dead radio station, then touch the console at the foot of the mast. The Listener hunts by sound: hard hand slams carry far, gentle pushes don't. It can't reach you on top of the cargo containers.

- Push off the ground and walls with your hands to move.
- Right stick turns. A or X starts, or tries again.

Everything is in `index.html`; there is no build step (three.js loads from a CDN). Movement, noise and Listener settings are in the `T` object near the top of the script. The map is under "Level": anything added there with `box(...)` or `cyl(...)` is solid and climbable.

## Credits

Player model: [Tinky Tank (Slendytubbies 2)](https://sketchfab.com/3d-models/tinky-tankslendytubbies-2-913c355f8c5046e48f49a9ba8f11df72) by [MatiasH290](https://sketchfab.com/matias029), licensed under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/).
