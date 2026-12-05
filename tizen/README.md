# Samsung TV app: Stremio + Live Video Player (one app), UNTESTED

One Tizen web app with a launch screen (Left/Right to choose, OK to open, Back returns to the launch screen, Back there exits).
- Stremio: the site is loaded inside the app. Pressing Play hands the video to the TV's native AVPlay player (hardware HEVC 4K/HDR, Dolby Digital Plus). Remote: Left/Right seek 10s, OK pause, Up/Down pick the audio track, Back returns to the site. Subtitles are not shown in AVPlay mode.
- Live Video Player: the site is loaded inside the app and plays with its own web player (not AVPlay).
- If the TV API is missing (e.g. opened in a normal browser), index.html just opens the Stremio site. redirect.html is the old plain wrapper (point config.xml at it to go back).

This folder is not signed, so it cannot be installed as is.
Needs: Tizen Studio with the Samsung TV Extension, a Samsung account, and a Samsung certificate profile made for your TV's DUID.
Steps: TV Smart Hub, Apps panel, press 12345, Developer mode ON, enter your PC's IP, reboot TV. In Tizen Studio open Device Manager, connect the TV,
import this folder as a project, sign it with your Samsung certificate profile, Run on TV (or Build Signed Package to get a .wgt).

Target TV: Samsung QE55Q70T (2020, Tizen 5.x). The icon file is named 1-icon.png because of how it was uploaded; config.xml points at that name.
Both sites keep their own unlock and settings in the app's browser storage (same github.io domain, different keys).
