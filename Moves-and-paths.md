# Moves and paths

The camera can be moved as a camera crew moves one. Each move is chosen under **Camera move** on the
camera's page, and none is kept from one flight to the next.

| Move | What the camera does |
| --- | --- |
| `stay here and follow` | It is left where it is, fixed to the ground (or to the spot over the ground that it is at), and turns after the ship as it flies off, a moment behind, as a hand on a tripod turns a camera. The shot of a launch from beside the pad |
| `circle the ship` | It goes slowly round the ship (**Circling** sets how fast, and which way) |
| `drift and follow` | For space. It is left where it is, going on at the speed the ship had, as a camera on a second spacecraft would: it drifts along its own orbit, a burn takes the ship away from it, and it turns to follow |
| `fly the path` | It flies through the points of the path set for the craft (below), in the time **Path takes** gives it |
| `track from afar` | (Since 0.7.0.) It is put down on the ground kilometres from the ship, to the side of its way with the sun behind it, and follows it out through a long lens, as the trackers that film real launches do (below) |
| `chase` | (Since 0.7.0.) It keeps station on the ship where it was when the move began, as a chase plane does, a moment behind every change of speed and way (below) |
| `the ship and its target` | (Since 0.8.0.) It keeps behind the ship and to the side, looking past it at what it is making for, both in the picture: a docking port, another craft, a world, the pad (below) |
| `on the ship` | (Since 0.8.0.) It is fixed to the part nearest it, where it is and looking the way it looks, as a camera bolted to the hull is (below) |

With **Zoom to keep the ship's size** on, a camera that stays or drifts draws its lens out as the ship
gets further off, so that the ship stays the size it was in the picture (as far as a 2400 mm lens, which
is what the cameras that follow real launches have). Set the focal length first: that is the size kept.

The modifier key (Option on a Mac, Alt elsewhere) and `T` leave the camera where it is and take it back:
near the ground it stays fixed to the ground, in space it drifts (in orbit, or above the air going fast or
high). The modifier and `G` fly the path, and stop it.

![A launch followed by a camera left 500 m from the pad: 5, 10 and 18 seconds after ignition](img/camera-follow.jpg)

*`stay here and follow`: the camera was left 500 m from the pad with a 35 mm lens, and followed the launch
from there.*

## Track from afar

Real launches are filmed by long-lens tracking cameras standing kilometres from the pad, panning and tilting to keep the
rocket in the frame and zooming to keep its size. `track from afar` puts the camera so: **Tracker's distance** off (4 km as
installed, 0.5 to 15 km), square to the ship's way over the ground (its nose's way on the pad), on the side where the sun is
behind the camera, so that the ship is lit and the camera is not looking into the light. It stands on the ground there, ten
metres up, and higher where the ground between rises (the line to the ship is cleared over twelve points along it, up to
300 m over the ground), and the lens is drawn out as the ship goes: a third of the picture's height at the start, kept so,
up to 2400 mm. It turns after the ship more closely the longer its lens, as a tracker's operator does.

## The chase

`chase` holds the camera at the place it had beside the ship when the move began, in the ship's own frame: along its way
over the ground, up, and across. A spring holds it there that settles in about two seconds without overshooting, and the
ship's own speeding up pushes it back (in the ship's frame the camera is a weight the ship pulls along): a burn leaves it
behind for a moment, and it closes up again; a turn swings it wide. It looks at the ship's middle and is kept level with the
horizon, as a chase plane's camera is, not rolled with the ship. To set the chase up, put the game's camera where the chase
plane is to be, then choose the move.

## The ship and its target (since 0.8.0)

The shot of a docking, or of a dogfight: the ship near and low in the picture, what it is making for beyond it and high.
`the ship and its target` frames the ship with the target set in the game (a craft, a docking port on one, or a world);
with none set, the nearest other craft within 2.5 km (not what a ship drops, nor a flag); with none near, the space centre's
launch pad within 30 km (once the ship is more than three of its lengths from it). The camera stands behind the ship from the
target and is lifted above the line between them (towards the sky; with the target nearly straight below or above, the way it
was last lifted, carried round with the line, so that it does not swing with the least drift; in space at first, towards the
orbit's up) and swung
35 degrees to the side the sun is on, so that the ship is lit as seen. It is so far back that the ship is a fifth of the
picture high through the lens set (a small probe at its true size, at least 6 m off), and so far up that the ship and the
target are two fifths of the picture apart; it looks between the two. A target so near that no height parts them that far
(two ports a few metres apart) is seen from the side, both in the picture. A spring takes the camera to its place and keeps
it there, settling in about three seconds without overshooting, so the ship turning, a new target or the target coming near
swing it round smoothly; it is kept level with the horizon and two metres above the ground. When the target is reached (the
ports latch and the two become one craft) and nothing else is near, the move ends and the game's camera is back.

Tried (2026-10-24, the Mac): the Mun as the target from an 80 km orbit (behind Kerbin then, so the ship was framed against
the night side), and a docking flown by the AI Bridge from 400 m, filmed every frame: the ship low on the right, the other
craft beyond it high on the left as it closed to the port; no flicker, jumps or jitter (the motion tool); the move ended
as the ports latched.

## On the ship (since 0.8.0)

A camera bolted to the hull, as real rockets carry them on their skirts and capsules at their windows: put the game's camera
where it is to be (within 60 m of the part, looking the way it is to look), then choose `on the ship`. It is fixed to the
part nearest it, in that part's own axes, and turns as the part turns; it shakes with the engines' roar as a camera on the
hull would (the nearer the engines, the more). The look is the camera's: Cinema Camera's lens, its camera bodies and LUTs, and
Natural Light's film look, not a filter. When its part comes away from the ship (a booster dropped), it goes on with the part,
as the cameras on real boosters do, watching the ship fly on, until the part is gone, no longer loaded or 2.25 km from the ship
flown; then the move ends and the game's camera is back. (Where Smooth Running is on it is placed as the cameras draw, from
where its part is drawn then: on a booster going its own way, or a ship turning fast, it does not lag or judder.)

Tried (2026-10-24 and 25, the Mac): fixed beside Kerbal X's side boosters on the pad and launched: the same view up the rocket's
side at lift-off, 8, 20 and 27 seconds, the sky darkening as it climbed; with its booster dropped it went on with it, 343 m
from the rocket at 34 s, clouds below; at 2.25 km off the game's camera took over, following the rocket.

## Held by hand, and the roar

**Hand-held**, 0 as installed (a tripod): from 0 to 1 the camera held in the hands, its picture wandering slowly and swaying
with the breath, the more through a long lens, while a move holds it (staying, tracking, the chase, a path). Whatever it is
set to, a camera near a launch shakes with the roar of every engine running within 6 km of it, once the sound has had time
to get there (a second for every 340 m), as strongly as the roar is loud: the more thrust and the nearer, the more.

## Pulling focus

**A pull of focus takes** 1.2 s as installed: when what the focus is on changes (the modifier key and `F`, or on the page),
the focus is pulled from the one to the other over that long, slowly at first, quickly through the middle and settling at
the end, as a focus puller turns the ring. 0: at the **Focus speed**, as before 0.7.0.

## Drift and follow

![A capsule over the clouds, seen from a camera left drifting 120 m from it through a 135 mm lens: coasting, burning away, and gone into space with the lens drawn out](img/camera-drift.jpg)

*`drift and follow`, recorded frame by frame in orbit 240 km up: the camera was left 120 m from the capsule
with a 135 mm lens; one second in, the capsule coasting beside it; five seconds in, burning away; eight
seconds in, gone up into space with the lens drawn out to follow (it reached about 2200 mm).*

When the move begins, the camera is given an orbit of its own: the one a thing let go of where the camera
is, moving exactly as the ship was moving, would have. It is made the way the game makes the ship's own
orbit from where the ship is and how fast it goes, and every frame the camera is put where that orbit has
it, as the game does for anything on rails. So it does not wander however long it is left, and nothing but
the ship's own engines (or the small difference between two orbits side by side) moves the ship in the
picture. Left beside a rocket that has not yet reached orbit, it drifts on the path the rocket was on,
and is taken back to the ship before it would reach the ground.

It keeps the roll it had when it was left (in space there is no level to come back to), and it turns after
the ship a moment behind, the more closely the narrower its lens sees, so that a ship burning away stays
in a long lens's picture.

A ship that has gone far, compared with how far off the camera was left, is seen from behind: one that
burns away from a camera 30 m off is end-on within seconds. For a ship seen side-on as it goes, leave the
camera a few hundred metres to one side of the way it will burn.

The move ends by itself when the ship is 250 km off or goes into the sphere of another world. Time warp
leaves it as it is: a camera left drifting 25 m from a capsule in orbit was 28 m from it after five minutes
of warp, which is what two orbits that close come apart by.

## Paths

![A path of four points round a rocket on the pad: from the assembly building's side, round and over the rocket, down to the tower's side through a longer lens](img/camera-path.jpg)

*`fly the path`: four points round a rocket on the pad (35 mm, 35 mm, 50 mm, 85 mm), flown in 8 seconds.*

A path is a few points, each a place, a way of looking and a lens. They are set on the camera's page,
under **Path**, with the camera put where each should be:

1. Put the camera where the shot is to begin (with the mouse, the game's keys and the zoom, as ever) and
   press **Put a point here**.
2. Move the camera to where it is to go next, and put another point. Up to twelve.
3. Press **Fly it** (or choose `fly the path` as the camera move, or press the modifier and `G`).

The camera goes through the points in order, the same time from each to the next, gathering speed over
the first fifth of the path's time and slowing to a stop over the last fifth, as a camera on a crane or a
dolly is moved. The line it takes is a smooth curve through the points (a centripetal Catmull-Rom curve,
which neither overshoots a point nor loops between two close ones). The way it looks is kept against
looking at the ship: points put with the game's own camera all look at the ship, and the camera then looks
at it all the way along; a point that looks beside the ship keeps it as far to one side there. The lens is
drawn in or out evenly in stops. When the path has been
flown, the camera stays at its last point until the move is changed, and then goes back to the ship.

**Take the last away** and **Clear** change the path. A path is kept for the craft being flown, under its
name, in the camera's settings file: the next time a craft of that name is flown, its path is there.

**The points go along with the ship.** They are kept relative to the ship's middle, turned the way the
game's own camera was turning with the ship when the first point was put:

* in the game's free camera (the usual one near the ground), north stays north and up stays up;
* in its orbital camera, the stars stay where they are;
* in its locked camera, the points turn with the ship;
* in its chase camera, they turn with the way the ship is heading.

So a path set round a rocket on the pad rises with the rocket if it is flown during the launch (for the
rocket leaving the camera behind, use `stay here and follow`), and a path set round a plane in the chase
camera stays beside it whichever way it turns.

The path's clock is the player's, not the game's: a path is flown in the time it is given whether the
game runs slow or fast (in time warp too). It stops while the game is paused.

## Between moves (2026-10-18)

When a move begins or ends (the camera left by the pad, sent back to the ship, set flying its path), the picture no longer
jumps from one shot to the next unless asked to: the last picture of the move that ends is kept as the near camera
finishes it (after the lens and the game's own effects, before any interface) and fades out over the next move's, a
dissolve, or goes down to black and the next comes up out of it. The move itself changes one frame later, for the picture
to be kept. The fade goes by the camera's own clock, so that in a film made frame by frame it lasts as long as it is set to.
Tried in the game: left by the pad as a rocket climbed, then sent back to it; the pad's last picture, smoke and sun, faded
over the rocket close by.

## In the cockpit

In the cockpit the game holds the flight camera to the kerbal's eye itself. A move ends when the cockpit is
entered, and the game's own hold is left alone; outside again, the camera is back with the ship. A path
cannot be set or flown from inside.

The lens itself does work there: it is put in front of the cockpit's own camera, so that the inside and
the view through the windows go through it together. The cockpit's zoom is the focal length (a Mk1 pod's
view is 60 degrees high, a 21 mm lens on full frame), and the focus finds the piece of the cockpit in the
middle of the picture: the instrument panel 20 to 33 cm from the kerbal's eye. With nothing of the cockpit in
the middle it focuses on what is seen outside. Until 2026-10-18 it did not: the cockpit's own invisible click-areas
for moving its camera (to a window, to the kerbal's face) stand just in front of the eye and over the windows, and
the focus took them for something seen, 16 to 20 cm off (the "window's frame" below was one). They are looked
through now. Tried in the Aeris 4A's cockpit on the runway: looking out of the front window, the focus on the
ground far ahead; turned 30 degrees, on the ground 937 m off; looking down, on the dashboard 0.9 m off.

![Looking up at the Mk1 pod's window at f/2: the focus found on the window's frame 16 cm from the kerbal's eye, and Kerbin outside soft, through the same lens](img/cine-cockpit.jpg)
