# Klipper setup

Clone this repository and run the install script:

```
cd ~
git clone https://github.com/vvuk/eddy-ng
```

2. Run the install script:

```
cd ~/eddy-ng
./install.sh
```

(If your klipper isn't installed in `~/klipper`, provide the path as the first argument, i.e. `./install.sh ~/my-klipper`.)

## Updating

Run a `git pull` and then run `./install.sh` again:

```
cd ~/eddy-ng
git pull
./install.sh
```

## Updating klipper

If you experience problems with updating Klipper via git commands after installing, clear out the changes made first:

```
cd ~/klipper
git restore src/Makefile klippy/extras/bed_mesh.py
```

And then update Klipper. Run `install.sh` again after updating.

## Installing `plotly` and `scipy` (highly recommended)

If you install `plotly` in your klipper python venv, some very helpful graphs will be generated that can help you (and me) diagnose issues. Installing `scipy` adds more detail to the plot and allows for more filter configuration. Often this is as simple as:

```
~/klippy-env/bin/pip3 install plotly scipy
```

(You may need to modify this if your Klippy venv is in a different location.)

Graphs are generated in `/tmp` -- it's handy to start a web server there by running `cd /tmp ; python3 -m http.server` so that you can just reload graphs as they're generated. This server listens on port 8000 by default, so for example a tap graph would be at `http://your-printer:8000/tap.html`
