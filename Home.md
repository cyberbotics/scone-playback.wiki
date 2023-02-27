# How to upload a scone simulation

## Generate the Webots animation from the scone simulation
1. Clone and enter this repository
```
git clone https://github.com/cyberbotics/scone-playback.git
cd scone-playback
```

2. Generate Webots animations files
```
python3 convert.py path_to_osim_file/osim_file.osim path_to_sto_file/.sto
```
3. Normally three files have been generated: `angles.json`, `animation.json` and `model.x3d`

## Upload the files to [simgait.org](https://simgait.org)
1. Go to the [animation page](https://simgait.org/animation)
2. Sign-in as a registered user (if not already done)
3. Click on `Add a new animation`
4. Enter a name for your animation
5. Add the three files generated in the previous step in their corresponding fields
6. Press add