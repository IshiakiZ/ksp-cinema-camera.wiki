# Real cameras and LUTs

*Made on 2026-10-19 and tried in the game that night, on the Mac: every maker's screen drawn and set from its lists, LogC3
flat and back again with its LUT, ARRI's, RED's and Blackmagic's false colour, zebras on the clouds at 70 %, peaking on a
rocket's edges, 3200 K blue in daylight. Not yet on Windows: the look's shader for Direct3D is still to be built, and until it
is the look is not drawn there (no log curve, LUT, white balance or exposure tool; the game's log says why).*

## Recorded as, and LUTs

A cinema camera records its picture in a **log** encoding: flat and grey, with every stop of light from deep shadow to
bright highlight kept, for grading later. On the set, a **LUT** (a look-up table: every colour of the picture mapped to
another) turns that flat picture into a finished-looking one on the monitor. Cinema Camera does both to the game's picture,
live, as the very last thing drawn (after the game's own tone and TUFX's, whose profile is never changed), while the camera is
on:

* **Recorded as:** as seen (the game's picture as it is), or one of eleven makers' log curves, each from its maker's published
  formula: ARRI LogC3 and LogC4, Sony S-Log3, Panasonic V-Log, Canon Log 2 and Canon Log 3, RED Log3G10, Blackmagic Film Gen 5,
  Fujifilm F-Log and F-Log2, Nikon N-Log. The picture's light is taken back out of its display encoding and put through the
  curve: middle grey lands where each maker puts it (LogC3 at 39 %, S-Log3 at 41 %, Log3G10 at 33 %...).
* **LUT:** none, one of Cinema Camera's own, or any `.cube` file put in `GameData/CineCamera/PluginData/LUTs/` (a 3D table, of
  any size: 17, 33 and 65 are usual; read when the game starts). A camera maker's own LUTs cannot come with the mod (their
  licences), but the player can put their copies in the folder. Cinema Camera's own, made from the same published curves:
  for each log, "*log* to Rec.709" (the curve undone, with a gentle film-like contrast round middle grey, white kept white),
  and five looks for the picture as seen: film print, bleach bypass, teal and orange, day for night, black and white.
* **LUT strength:** how much of the LUT is laid on, 0 to 1.

A log with its own "to Rec.709" LUT comes back close to the picture as seen; the log alone is the flat picture a camera's
monitor shows with its LUT off.

## Real cameras

**Camera** picks one of 46 real cameras. Its screen takes the viewfinder's place (with **Viewfinder** on), laid out, worded and
coloured as its maker's own, looked up in the makers' manuals and simulators; and the lens sees as it does on that camera's
sensor, by the width of the format it records (a 50 mm lens on an ALEXA 35 in 4.6K Open Gate sees what it sees on the real one).

| Maker | Cameras | Its screen |
|---|---|---|
| ARRI | ALEXA 35, ALEXA Mini LF, ALEXA Mini, AMIRA, ALEXA 65 | the live view's strip under the picture: STBY or REC, FPS, SHTR, EI, ND, WB and CC; the lens's T-stop, focus and focal length, the timecode; a thin strip over it: the format and codec, the look, the media and power |
| Sony | VENICE 2 8K and 6K | the home screen's six tiles along the foot (FPS, EI, Shutter, ND, Look, WB), orange values under white labels, and its status line |
| Sony | FX9, FX6, FX3, FX30, BURANO | the FX6's screen display: words round the picture, the format, frame rate, codec, look and LUT down the right, ND, iris, ISO or EI and the shutter speed along the foot, a histogram |
| RED | V-RAPTOR [X] 8K VV, V-RAPTOR XL [X], V-RAPTOR 8K S35, KOMODO-X, KOMODO | rows over and under the picture: frame rate, ISO, iris, shutter, white balance, tint, format, codec, look; the histogram with its goal posts and traffic lights, the timecode, record state, media, battery |
| Blackmagic | URSA Cine 12K LF, URSA Mini Pro 12K, PYXIS 6K, Cinema Camera 6K, Pocket 6K Pro and 4K | Blackmagic OS: the see-through strip across the top (FPS, SHUTTER, IRIS, the timecode red while recording, ISO, WB, TINT, battery), the histogram, the media's time left, the record button and the sound along the foot |
| Canon | C400, C80, C500 Mark II, C300 Mark III, C70, R5 C | the onscreen displays of its manuals: the media, STBY or REC, frame rate, timecode and battery along the top, the lens down the left, the format down the right, the exposure bar and a waveform, and along the foot the white balance, ND in stops, iris, ISO and the shutter angle |
| Panasonic | VariCam 35, VariCam LT, AU-EVA1 | the status display: one line of small words across the top and one across the foot (23.98fps 180.0deg ISO800 A5600K+0.0 T2.8 ... ND:0.6), the spot's brightness in stops, a waveform |
| Fujifilm | GFX100 II, X-H2S, X-H2, X-T5 | its movie screen: the movie mode and compression, the time, white balance, F-Log2 and view assist, an exposure scale, the timecode, and along the foot SS, F, ISO; a histogram |
| Nikon | Z9, Z8, Z6III | its video screen: black strips over and under the picture (REC, the footage's length, the time left; the shutter speed, aperture, ISO, battery) and a red frame round the picture while recording |
| Panasonic LUMIX | S5II, S5IIX, S9, S1II, S1IIE, S5, S1H (in V-Log at 640) | the S5II's video live view: a black strip over the picture (V-LOG and LUT, MOV, the resolution, its sampling, the frame rate, FULL or APS-C, the focus mode, the white balance) and one under it (the record dot, M, the shutter speed as its denominator, F, ±0, ISO, the two cards, the time left, the battery); the time code and time recorded at the lower left, a waveform |

**Setting it as on the camera:** click a value on its screen and pick from the steps the camera itself offers: the frame
rate (up to the camera's fastest), the shutter (an angle at the frame rate on cinema cameras, 172.8° at 24 frames a second
being 1/50 s; a speed on Sony's FX cameras, Fujifilm's, Nikon's and the LUMIX), the exposure index or ISO (from its own list), its own ND
filters (named as it names them: 0.6 or Clear on an ARRI, 1/16 on an FX6, 2 stops on a Canon), the iris, the white balance and
tint, the format, the monitoring LUT on or off, its exposure tool and focus peaking. A click elsewhere closes the list.
Underneath they are Cinema Camera's own settings (the shutter, the film speed, the grey filter, the aperture), shown in the
camera's words, so the depth of field, the motion blur and (with the exposure set by the camera) the brightness follow them.
Picking a camera sets what it records (its maker's log), its monitoring LUT ("*log* to Rec.709") and its own exposure index.

**White balance and tint** (on every camera, and Cinema Camera's own): what colour of light the camera takes as white. The
game's own light stands for daylight at 5600 K; set the camera to 3200 K (tungsten) and the daylight comes out blue, as it
does on a real camera; higher, warmer. Worked out from a black body's colour at each temperature.

**Exposure tools**, drawn into the picture from its light before any LUT, as cameras judge exposure. Each judges the picture
smoothed over a few dots, as a camera's own tools see it, so that the film's grain does not speckle them:

* ARRI's false colour: the picture in grey, purple at the noise floor, blue just above it, green at middle grey, pink about a
  stop over (skin), yellow near clipping, red clipped.
* RED's exposure check: the picture in grey, purple where it would be noisy, red where any colour clips; with the histogram's
  goal posts (the share at the floor, at the left; the share clipped, at the right) and the traffic lights (red, green and
  blue, each lit while its colour clips in more than a little of the picture).
* Blackmagic's false colour: purple and blue at black, green at 38-42 % (grey), pink at 52-56 % (skin), yellow and red at white.
* Zebras: drifting stripes wherever the picture is at or over a level (on the cameras without false colour).
* Focus peaking: edges in focus (found as the difference of two blurs, the band of fine detail only an edge in focus has) lit
  in the maker's colour (ARRI's, RED's, Fujifilm's and Nikon's red, Blackmagic's green, Sony's,
  Canon's and Panasonic's white).

The media's time left is worked out from the room on the computer's own disk and what the camera writes a second; the
battery is the craft's electric charge. The cameras' sound meters stay empty: the camera hears nothing of the game.
