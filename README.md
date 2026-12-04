# kikerkov.github.io

Root site. Its main job is `/.well-known/assetlinks.json`, which proves to Meta Quest that the
**The Box VR** app (`io.github.kikerkov.theboxvr`) and the web app at
[kikerkov.github.io/the-box-vr](https://kikerkov.github.io/the-box-vr/) belong together.
An immersive Quest web app does not launch without it. `.nojekyll` makes GitHub Pages serve the
`.well-known` folder. The home page forwards to the app.
