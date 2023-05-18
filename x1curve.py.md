# x1curve.py

You need python 3.9.10 or above to run the program.  
Other version may also fine but not tested.

## Setting
Use `notepad.exe` open `x1curve.py`,  
follow the comment to fill these variables:
- `targetProfile`  
  Profile number created in step "Placeholder"
- `targetClock`  
  What max frequency do you want to set  
  You can use this command to get your available frequency:  
  `nvidia-smi -q -d SUPPORTED_CLOCKS > SUPPORTED_CLOCKS.txt`  
  and find your MHz in created `SUPPORTED_CLOCKS.txt`  
  **Do not enter any larger than you have**  
  **x1curve only designed for underclock instead of overclock**
- `enableUnderclock`  
  To `True` in case you have pasted your curve to `UnderclockCurve.xml`
- `minClock`  
  Value appears at left bottom corner when a point is dragged to minimum

## Run
Close running X1 first.
```
cd precision-x1-curve-editor
python x1curve.py
```
Open X1, load your profile to see if you get desired effect.  
You may also drag "MEMORY" to minimum to save furthermore power.

## Troubleshoot

### Curve is distorted after reboot, target 708, curve is not straight, some frequency is 721
After [this fix](https://github.com/mhtvsSFrpHdE/precision-x1-curve-editor/commit/2317e5920de3669d99e8469296a190fdcf4605ec), it shouldn't happen.  
You can also try to fix manually, load profile 9 mentioned in wiki,  
close X1, open X1, load profile 0 to see if it gets fixed.

If profile 9 is also not a straight line, make sure you make profile 9 in a clean environment.  
No interferences by other GPU software, not running 3D application, idle status, no boost.

### Line is straight, target 1012 but get 1037
GPU may try to boost one or two frequency level.  
You may target 987 to boost 1012.