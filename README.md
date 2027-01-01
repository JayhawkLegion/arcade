# Arcade

Twenty-two small arcade games that run in a browser, built to be played with one thumb on a phone.

Everything lives in **one self-contained `index.html`** — no build step, no package manager,
no dependencies. The only thing fetched from the network is a Google Fonts stylesheet, and
the games play fine without it in fallback fonts.

## The games

A menu offers all twenty-two, each card showing the shared top score and initials under its picture.
Picking a game, from its card or from the ☰ menu in the top-left corner, opens it **full screen**:
the board fills the screen under a slim bar holding the ☰ games menu, `← Games` and an
`Exit full screen` toggle that brings the settings back.

### Rally

Paddle and ball with real gravity. Keep the ball off the floor, clear a board of coloured
bricks, and the next board starts with gravity 5 higher than the last.

- The ball is served from just below the lowest brick, dead centre, falling straight down —
  your first paddle hit sets the whole opening angle.
- Where you hit the paddle sets the rebound angle, so placement is the skill.
- Bounce is held at or above whatever it takes to reach the ceiling, so trapping the ball
  above the bricks stays possible at any gravity. It only ever changes at a board boundary.

Tunable: gravity, bounce, bricks per row, rows, hits per brick, paddle size.

### Astro Smash

A cannon on the bottom rail against falling rock.

- Rocks fall at an angle and leave through the sides. A large one splits into two mediums,
  a medium into two smalls. Points run backwards — large pays 5, small pays 25 — so the
  value is in the follow-up, not the first shot.
- Rocks that reach the floor cost nothing. Only the ones that hit you cost a life.
- **Spinners** (red diamonds) end the run outright if they touch the floor — lives don't
  save you. One that drifts off the side is harmless, so read the angle before spending shots.
- **Gunships** cross near the top from the first grey wave onward, firing rounds that pass
  straight through rock but can hit you. Worth 150, more than anything else on screen.
- The sky cycles black → green → blue → grey → orange, one colour per wave. Completing a
  full cycle earns a life, so the backdrop doubles as the bonus-life clock.

Tunable: fall speed, spawn rate, fire rate, lives, spinner frequency, bonus-life interval.

### Snake

Grid movement, swipe or arrow to turn, eat to grow. Reversing into your own neck is rejected
rather than fatal, and the cell your tail is vacating is legal to enter, so following your own
tail is safe. Every segment shortens the tick, so you build the difficulty curve yourself.

Tunable: speed, grid size, walls vs wrap.

### Drift

Free movement — the craft follows your finger anywhere on the field. Collect gold orbs,
avoid drifting hazards. Surviving scores on its own, so a cautious run still counts; chasing
gold pays far better and is how you get hit.

Tunable: hazard speed, hazard count, orb rate, lives.

### Battery

Missile defence. Tap the sky to detonate; every warhead you kill chains a smaller blast, so a
well-placed first shot can clear a whole volley. Warheads aim at bases that are still standing,
so pressure concentrates as you lose ground. Your only limit is how many blasts can be live at once.

Tunable: fall speed, blast radius, concurrent blasts, base count.

### Hopper

Cross the road, ride the river, fill the five bays at the top. A tap hops forward, a tap beside
the frog hops left or right, and every swipe is exactly one hop in its direction, so it plays
with a thumb.

- Five lanes of traffic, a safe verge, then five lanes of river where logs and turtles are the
  only floor. Whatever you ride carries you, and being carried off the edge counts as a fall.
- Diving turtles flash pink before they go under and take their passengers with them.
- Each new row pays 10; a bay pays 50 plus 10 for every second left on the timer. A fly in an
  empty bay is worth 200 more. All five bays clears the level for 500, and the next is 12% faster.

Tunable: traffic speed, timer, lives, diving turtles.

### Invaders

The marching formation. Drag to move the cannon, hold to fire.

- The block steps sideways, drops a row at each wall, and steps faster as it thins, so the last
  invader is the quickest thing on the screen.
- One shot in flight at a time by default, as in the original, so a miss costs time.
- Four bunkers erode under fire from both sides and are rebuilt every wave. The mystery ship
  pays 50 to 300. Letting the formation reach the ground ends the run outright.

Tunable: march speed, return fire, shots at once, bunkers, lives.

### Blocks

Falling pieces on a 10 by 20 well, with a seven-piece bag, hold, a ghost piece and standard
wall kicks.

- Drag sideways to slide and down to ease it lower; flick down to drop, flick up to hold. A tap
  on the right half turns it clockwise, on the left half anticlockwise.
- One to four lines pay 100, 300, 500 and 800 times the level. A level is ten lines.

Tunable: start level, preview length, ghost piece.

### Lander

Hold anywhere to burn; the craft leans toward your finger and snaps upright when you let go.
Close to the ground it holds itself nearly upright, and the engine always beats gravity by a
fixed margin, so a late burn still stops you in a short distance.

- Land with both feet on a pad, falling slower than the legs can take, near upright and barely
  drifting. Telemetry under the score turns green inside every limit.
- Pads pay 50 times their multiplier (x2, x3, x5 — the narrower, the better), doubled for a
  perfect touchdown. A landing refunds 100 fuel and a crash costs 150. The run ends when the tank
  is dry. The field wraps at the sides.

Tunable: gravity, fuel, leg strength, arrival drift.

### Sortie

A side-scrolling cave run. The landscape slides left; you fly forward, back, up and down
between the ceiling and the floor while squadrons fly at you from the right.

- Drag anywhere and the ship moves as far as your finger does (relative drag), so your thumb
  never covers it. Holding fires.
- Rock, an enemy or an enemy shot each cost a ship; you start with three. A new ship blinks for
  two seconds, safe from enemies but not from the walls.
- Enemies ride the cave as a fraction of its height, so a squadron follows the walls. Darts,
  weavers, then divers (wave 2) that home on you and two-hit gunners (wave 3) that shoot back.
- Kills pay 100 to 250, a whole squadron 300 more, a cleared wave 250 times its number. Each wave
  scrolls a little faster with a narrower cave. Another ship every 20,000.

Tunable: scroll speed, cave height, squadrons per wave, enemy speed, fire rate, return fire, ships.

### Upriver

A vertical river run in the spirit of the early-80s classics. The river scrolls down the screen
while you fly up it, between green banks, toward a bridge you have to blow up to go on.

- The course is built from a fixed seed, so the river (its bends, islands and where the boats
  and fuel depots sit) is the same every game. Each stretch between bridges narrows to a neck
  at the bridge.
- Drag anywhere to steer (relative drag) and hold to fire. Higher on the screen flies faster,
  lower slows you down.
- Fuel drains all the time; fly over a FUEL depot to refill, or shoot it for points. Running dry,
  touching the bank, a standing bridge or anything else costs a jet, and you restart at the last
  bridge you blew with that stretch reset.
- Boats from the start, helicopters after the first bridge, planes crossing the screen after the
  second. Boats 30, helicopters 60, planes 100, fuel depots 80, bridges 500. Each bridge makes
  the river 4% faster. You start with three jets, and get another every 10,000.

Tunable: river speed, fuel tank, traffic, fire rate, jets.

### Forge

A side-scrolling shooter in the spirit of the late-80s power-up classics. Thin living walls run
along the very top and bottom, and the stage is scripted: the same series of enemies flies the
same patterns at the same points on every run, so it can be learned.

- Enemies come in series (a snake, a loop, a dive, a column, a U-turn, gunners that stop and
  shoot, ships from behind, and walkers that stride along the top or bottom land, stepping
  forward and back to line up a shot). Every other series, in a fixed order, carries a build chip
  (the corner tracker marks it). Shoot down every ship in it and the last one left turns gold;
  it drops the chip, which drifts to you when you get close. Let one escape and the series pays
  nothing. A full series without a chip still pays its 500.
- Each stage starts wide open. As it nears the bosses the land grows in from both edges, cycling
  through hills, spires, steps and pinches, and flying patterns squeeze into the space left. It
  opens up again just before the fight.
- Tap **BUILD** (or press B) at any time to freeze the game and spend chips; Resume counts down
  3, 2, 1 before play goes on. Speed boost 1 then
  2, left shooter (fires backward) 1, up shooter and down shooter (fire ahead at an angle, handy
  against walkers) 2 each, top pod and bottom pod (a small ball above or below the ship that fires
  ahead; enemy fire or a wall that reaches a pod knocks out the pod instead of the ship, and it
  can be bought again) 2 each, rapid fire 2 then 3, force shield (absorbs one hit) 3, ring shot
  (wide) 3, laser (long, pierces) 4. Rings and laser are alternative bullet types for every gun;
  buying one replaces the other. Number keys 1 to 0 buy from the menu.
- Losing a ship loses every upgrade, but unspent chips are kept. Three lives, another every
  40,000.
- At the end of the stage the scroll stops until every boss is down. Stage 1 is a dragon on the
  left that breathes bursts and, below half health, fans of fire. It is behind you, so a left
  shooter is the natural answer. Stage 2 adds a green snake on the right that spits spreads of
  purple blobs, so you are caught between them. Stage 3 adds a yellow bird hovering above whose
  wingbeats send out rings of wind: they never hurt, but they shove the ship (and your finger's
  anchor with it) toward fire, walls and teeth. Stage 4 adds a blue eye that roams the whole
  board on its own path; it never shoots, but it shrinks as you hit it and speeds up as it does.
  From stage 5 the newcomers follow Life Force: a giant brain whose two tentacles grab at you
  (stage 5) and a core with four arms that spin, stop, reverse and reach in and out (stage 6);
  only the brain and the core take damage, the tentacles and arms just block. Every boss with an
  attack telegraphs it first. Embers keep coming during the fight and pay chips, so you can
  rebuild mid-fight.
- Each stage repeats the same pattern faster, and every group flies one more ship than the
  stage before (a group of 4 becomes 5, then 6), embers included. Each boss pays 5,000 times
  the stage and is a quarter tougher than the stage before.
- Ships 100 (gunners 150 and walkers 200, two hits each), a full series 500, a chip 100.

Tunable: scroll speed, enemy speed, return fire, fire rate, boss toughness, lives.

### Breach

A portrait take on the early-80s shield-breaking classic. A creature sits at the top behind an
arch of small shield cells, drifting side to side; you fly a fly-like ship below.

- Drag to fly (relative drag) and hold to shoot in the direction you are flying. Shots and
  bites both clear cells, 32 points each.
- Fly into the shield to eat a cell, or touch the creature, and the cannon appears at the
  bottom, following you along. Lift your thumb to fire it straight up (Enter or X on a
  keyboard). The blast stops at the first cell it meets, so carve a gap and time the shot. In
  this version the blast does not hurt your own ship.
- A slow homing missile chases you all the time. The shimmering neutral zone across the middle
  hides you from it, but you cannot shoot from inside it. Every few seconds the creature spins
  into a swirl and hurls itself at you; from level 3 it bends toward you while it's closing in.
  Dodge it and it flies on clean off the board, then drops back in from the top to its place
  behind the shield.
- The creature pays 1,000, the swirl 2,000 as it spins up and 6,000 in flight (plus a life).
  Odd levels have a fixed arch, even levels a shield whose cells flow round it. Another life
  every 20,000.

Tunable: flying speed, missile speed, swirl attacks, shield depth, lives.

### Swoop

A take on the late-70s formation shooter. Forty-six aliens sway in formation at the top: two
yellow flagships, six red escorts, eight purples and thirty blue drones.

- Drag to slide (relative drag) and hold to fire. Only so many of your shots can be in the air
  at once (two by default; the original allowed one), and the next one waits on the nose.
- Aliens peel off from the edges of the formation, loop out and swoop down at you, dropping
  bombs, then come back in from the top to their place. A flagship dives with up to two escorts.
- In formation: drones 30, purples 40, escorts 50, flagships 60; diving, double. A diving
  flagship pays 150 alone, 200 with one escort still beside it, 300 with two, and 800 if you shot
  both escorts first. The last few aliens dive twice as often. Another life every 10,000.
- **The tractor beam**, borrowed from the sequel. A flagship sometimes dives alone, hovers over
  you and lowers a beam. Caught, your ship is hauled up to sit above it (a life gone). Shoot that
  flagship while it is out of the formation and your ship drops back and docks beside yours as a
  **dual ship**: two shots per volley, double the shot cap, and twice as wide a target, where a
  hit costs one half rather than a life. Shoot the flagship in formation instead and the captured
  ship turns hostile (500 in formation, 1,000 diving); hitting the captive itself destroys it.
  Shooting the flagship mid-capture saves the ship outright. No beams while you fly the dual ship.
- **Bonus rounds**, also from the sequel. After every fifth wave, five groups of eight fly a single
  curving pass across the screen, one group after another, and whatever survives leaves at the
  far end. They don't shoot or dive. Each hit is 100, and shooting the last ship of a group you
  shot down completely pays a group bonus: 1,000 in the first bonus round, 500 more in each one
  after, up to 3,000. A tally follows, then the next wave in formation as before.

Tunable: dive rate, alien speed, return fire, shots on screen, lives.

### Crawler

A take on the early-80s centipede shooter. A centipede winds down through a field of mushrooms
toward your shooter, which moves freely in a patch at the bottom.

- Drag to move (relative drag, both ways) and hold to fire. One very fast shot at a time, so you
  fire faster the closer the target. Mushrooms block your shooter as well as your shots.
- The centipede crawls sideways until it meets a mushroom or the wall, then drops a row and
  turns. Once it reaches the bottom it climbs back up through your patch, and fresh heads start
  crawling in from the sides.
- Hit a segment and it becomes a mushroom; the piece behind it grows a head and goes its own way.
  Heads 100, body segments 10, mushrooms 1 (four hits each). From wave 2 one segment at a time
  breaks off as a separate head, and every wave brings new colours and 5% more speed.
- The spider zigzags through your patch eating mushrooms: 300, 600 or 900, more the closer it is
  to you when hit. From wave 2 a flea drops when your patch runs low on mushrooms, sowing more
  (two hits, 200). From wave 3 a scorpion crosses the upper field poisoning mushrooms (1,000); a
  centipede that meets a poisoned mushroom plunges straight down.
- Lose a shooter and the damaged and poisoned mushrooms grow back, 5 points each, before the
  centipede starts again from the top. Another life every 12,000.

Tunable: crawl speed, segments, mushrooms, spider, lives.

### Lance

A take on the early-80s flying joust. You ride a flightless bird over ledges and a lava pit,
and the arena wraps at the sides. Riders materialise on four low raised pads, which you can run
straight up onto and off again.

- Tap to flap, on the side of your rider you want to go; hold to keep steering that way. On a
  ledge you run; walk off and you glide. Arrow keys steer and Space flaps on a keyboard.
- When two riders meet, the higher one unseats the other; level lances bounce apart. Bounders
  500, Hunters 750, Shadow Lords 1,500.
- An unseated rider drops an egg. Collect it for 250, 500, 750 and then 1,000 each, plus 500 if
  you catch it in the air. Leave it and it hatches into a rider one rank tougher; touch the
  hatchling before its buzzard arrives for 1,000.
- Take too long over a wave and a pterodactyl comes hunting. Only a lance straight into its open
  beak kills it (1,000); after it takes a life it leaves for a while. From wave 3 a hand reaches
  out of the lava for anyone flying low over it; five hard flaps break its grip.
- Every fourth wave is a survival wave: clear it without a fall for 3,000. Another life every
  20,000.

Tunable: rider speed, hatch time, gravity, how long before the pterodactyl, lives.

### Burrow

A take on the early-80s digging game. You start in the middle of four layers of dirt with
monsters waiting in tunnels of their own.

- Drag the way you want to go (a stick that follows your thumb) and you dig as you walk, 10 a
  tile. You turn at tile centres, so a sideways nudge lines you up on the next row first.
- Tap to fire your pump down the tunnel (it can't pass through dirt), then keep tapping, or hold
  still, to blow the monster up: four pumps pop it. Leave it and it shrinks back and comes on
  again. Pops pay 200 near the surface up to 500 in the deepest layer, double for a Fygar pumped
  from the side.
- Pookas and Fygars follow your tunnels; now and then one turns into a pair of drifting eyes that
  pass through the dirt toward you. Fygars breathe fire along their row, through dirt too.
- Dig out from under a rock and step away: it wobbles and drops, crushing any monster it touches
  on the way down, drifting eyes included, and you if you are under it. One monster 1,000, two 2,500, three 4,000. Drop two rocks and a vegetable appears
  in the middle for ten seconds.
- The last monster left makes a run for the top-left corner, and the round ends when it gets
  away. Each round adds speed, and every other round one more monster. Another life every
  20,000.

Tunable: monster speed, monsters, ghosting, rocks, lives.

### Cortex

An original arena shooter in the spirit of the early-80s robot-arena games. You are a little
person with a very big brain, starting in the middle of a gridded arena full of robots.

- Drag anywhere to walk (a stick that follows your thumb); you fire the way you walk for as long
  as your thumb is down, and keep firing the last way you went when you stand still. Up to six
  shots fly at once, and a shot that leaves the arena is gone. Arrow keys walk and fire; Space
  fires standing still. Everything is drawn as chunky pixel sprites.
- Ticks hop straight at you (100). Pylons stand and crackle (25). Bruisers, from wave 2, can't be
  destroyed, only shoved back by your shots, and they trample strays; they start at half pace and
  catch up with the other robots by wave 7. Spitters, from wave 3, keep
  their distance and lob orbs (500; orbs 50). A wave ends when the Ticks and Spitters are gone.
- Strays wander in at random and slip away after a few seconds. Walk over one for 1,000, then
  2,000, 3,000, 4,000 and 5,000 each for the rest of the wave.
- Every wave brings a few more robots, all 10% faster than the last wave's (up to double speed by
  wave 11). Clearing a wave teleports you to the next board: coloured rectangles stream out from
  you as you shrink away, then rush back in to the middle, where you and the new robots fade in.
- Lose a life and you start again in the middle, with the robots that are left scattered away from
  you. Another life every 25,000.

Tunable: robot speed, crowd, shots on screen, how often strays appear, lives.

### Lemonade Rush

An original bar-serving game in the spirit of the early-80s soda-fountain classics. Four bars run
down the screen; thirsty customers come in at the doors on the right and walk up the bars toward
you on the left, and one lemonade tap sits at the top.

- Tap a row to go there. Stand at the tap and a glass fills in under half a second; tap a bar and
  you hop down to it and the glass slides away as you arrive. Tap the bar you're at to slide
  another. On a keyboard, Up and Down move a row, Right and Left walk along a bar, and Space
  slides.
- Empty-handed, tap further along your bar to walk out along it: to grab a tip, or to meet an
  empty part way and catch it early. Tap any other row, the tap or your bar's end and you dash
  straight back to the end of the bar first, so walking out never strands you.
- The first customer up the bar catches it (50) and is knocked back a little; one knocked right out
  of the door leaves happy at once. Otherwise they drink and send the empty sliding back. Be at the
  end of that bar, or out along it in its way, to catch it (100). Every happy customer who walks out
  pays 100. About a quarter of drinks leave a tip on the bar part way down for seven seconds (250).
- You lose a life if an empty smashes at your end, a full glass slides off past the door with no
  one to catch it, or a customer reaches your end of the bar. The bars are then cleared and anyone
  still waiting comes back in later.
- Each level brings two more customers (8 on level 1), walking 5% faster and coming in a little
  more often, and more of them staying for a second or third drink (dots over their heads), from
  none on level 1 to about a third by level 5. Clear a level for a 500 bonus plus 100 a level.
  Another life every 20,000.

Tunable: customer speed, crowd, slide speed, thirst, lives.

### Thicket

An original top-down jungle commando game in the spirit of the mid-80s run-and-gun arcade
games, for one player or two together. You push up the screen through the jungle toward a fort,
and the jungle scrolls down to meet you.

- Drag to move; you fire the way you move for as long as your thumb is down, and keep facing
  that way when you stop. A quick tap throws a grenade the way you're facing; it always lands
  34 units ahead (about a third of the way up the screen), flies over cover and blows up whatever
  is near where it lands. Whenever you can throw, a target in your colour sits where a grenade
  would land, so you can line it up first. In flight a cross in your colour marks the landing spot, with a dashed
  ring for the blast's reach and a shadow tracking it over the ground; a scorch and cross stay
  for a couple of seconds where it went off, so you can see how far off a miss was. On a keyboard: player 1 uses W A S D, F to fire
  and G for a grenade; player 2 the arrows, Enter and the full stop. On your own either set
  works, and Space fires.
- Enemy riflemen (100) shoot at you, grenadiers (200) lob grenades that land where you were
  standing (a red ring shows where), and bunkers (500) fire short bursts and take five bullets
  or one grenade. Trees, rocks and sandbags stop bullets both ways; water slows you and you
  can't throw from it. Your shots only carry so far.
- Shoot open the supply crates: five more grenades, a double shot then a spread of three (lost
  when you lose a life), or a 1,000 medal.
- From stage 2, empty tanks are parked in the jungle (one for each player; a second lot from
  stage 4). Walk into one to climb in and drag to drive: twin machine guns fire the way it
  faces, a tap fires the cannon (a shell that blows up whatever it meets), and soldiers in the
  way go under the tracks. Bullets and grenades wear down its armour instead of you, and it
  burns fuel. When either runs out it catches fire, and you have 2.5 seconds to jump out (tap
  the tank, or E / comma) before it blows. Climb out any time and it waits for you.
- From stage 3 a helicopter waits on a pad (one for each player). Walk onto it to take off: it
  flies over trees, water and walls, its guns fire over cover, and a tap fires a pair of
  rockets. Grenades can't reach it, but bullets can; it has 12 armour and 25 seconds of fuel
  against a tank's 20 and 30, and goes down in a spin when either runs out. Tap it to drop out
  onto the ground below.
- Enemy gunships fly in from stage 3 (two at once from stage 6, none once the fort is in
  sight): they hover ahead of you, drift side to side and strafe you in bursts that fly over
  any cover, then head home after about 20 seconds. They take 10 bullets, or 4 from a shell or
  rocket, and grenades can't touch them: 2,000.
- Each stage is 1,500 units long and ends at a fort: a wall with two gun towers (1,000 each)
  and a gate that takes 30 hits (a grenade counts as 6). Blow the gate (3,000) to clear the
  stage for a bonus of 2,000 plus 1,000 a stage, then on to a fresh stretch of jungle where the
  enemy fires 10% more often. Another life every 20,000.
- Two players: tap "2 players" (or press 2) on the start card. Each takes a half of the screen,
  or a set of keys, with their own lives, grenades and score. Whoever lags at the bottom edge
  is carried along as the leader pushes up, unless they're stuck behind something, and then
  the jungle waits. Two-player games stay off the high-score board.

Tunable: troops, enemy fire, starting grenades, supply crates, lives.

### Lemonade Rush 2.0

A separate sequel to Lemonade Rush, with three different bars to run in turn and a shell game
with shaken cans between rounds. Customers start slower than in the first game, but more of them
come in.

- Every bar has its own keg of lemonade across from its end. Tap a keg and you go to that bar and
  fill a glass; the moment it's full (under half a second) it slides away down the bar. Tap a bar
  itself to go there without pouring, ready to catch an empty. Empty-handed, tap further along
  your bar to walk out for a tip or to meet an empty early. On a keyboard, Up and Down change
  bars, Space pours, and Right and Left walk along a bar.
- Serving, catching, tips and losing a life work as in Lemonade Rush: 50 when a customer catches
  a glass, 100 for each empty you catch, 100 for each happy customer, 250 for a tip, and a life
  lost if a customer reaches your end, an empty smashes, or a glass slides out of the door.
- The three bars: the Corner Stand (four long bars), the Boardwalk (short at the top and longer
  down the screen, each with its keg at its own end, so you run across as well as up and down),
  and the Back Porch (flipped: you're on the right, sliding glasses to the left). Each bar starts
  with 13 customers. Clearing one pays 500 plus 100 for each bar cleared so far, this one
  included.
- After the Back Porch comes the can game. The bartender shakes every can on the table but one,
  then shuffles them, passing them in front of and behind each other. Tap the one he didn't
  shake for 3,000 times the round. Open a shaken one and it sprays lemonade everywhere: no bonus,
  but no life lost. The first round has six slow swaps; each round adds two and goes about 18%
  faster, and from round 3 two pairs sometimes swap at once.
- Then the three bars come round again: three more customers each, walking 15% faster (up to
  3.4 times), coming in more often, more of them staying for another drink, and the Boardwalk's
  bars 10% shorter each round (down to 60%). Another life every 20,000.

Tunable: customer speed, crowd, slide speed, thirst, lives.

### Thicket 2.0

Thicket redrawn in the owner's own chunky pixel art: the commandos, riflemen and grenadiers, the
tank and both helicopters, the bunker, gun towers, wall and gate, the crates and pickups, and the
trees, rocks, sandbags and river are all pictures now rather than shapes drawn in code. Everything
else plays exactly as Thicket does, with its own high score and its own place on the board.

- **The pictures** are built into `index.html` as data, so the game still works offline and in
  the Artifact copy. If one ever fails to load, the original Thicket drawing stands in for it.
- **What the game still draws itself:** rifle and gun barrels (so they can aim), helicopter
  rotors (so they can spin), shadows, hit flashes and burning, the fuel and armour bars, and
  all the grenade, aim and blast markers.
- **Grenadiers** are the rifleman picture recoloured grey, so they're easy to tell apart.

Tunable: troops, enemy fire, starting grenades, supply crates, lives.

## High scores

A screen off the menu shows the **shared top 5** for every game, from every device, each entry
with three initials, the score, a detail (wave, lines, level…) and the date and time in US
Central. Under each game it also shows your best on this device, read from the game's own
`localStorage` record so it can never disagree with the in-game HUD.

- **Only default settings count.** A run can enter only if it started on every game's default
  settings and none of its settings were touched before it ended — moving a slider and putting
  it back still disqualifies that run. A top-5 run on custom settings gets a note saying so.
- **Initials.** A qualifying score opens a three-letter initials box at game over. The last
  initials used on the device are pre-filled. Skip leaves the board alone.
- **Where it lives.** The site is static, so the board is a Google Sheet behind a small Apps
  Script web app, `tools/leaderboard.gs`. The sheet *is* the board: it only ever holds each
  game's top five, the script stamps entries in Central time, and you can fix or delete any row
  there directly. Nothing can prove a score was really earned, so the sheet is where to tidy up.
- **Switching it on.** Paste the web app's `/exec` URL into `ARCADE_LEADERBOARD_URL` in the
  self-hosted block of `index.html`. Empty means off, and the screen falls back to this device's
  bests. The Artifact copy never has it (the build strips that block), and the service worker
  never caches it, so the board is always live.

### Setting up the sheet

1. Create a Google Sheet (any name). **Extensions → Apps Script**.
2. Replace the editor's contents with `tools/leaderboard.gs` and save.
3. **Deploy → New deployment**, type **Web app**, execute as **Me**, access **Anyone**. Authorise it.
4. Copy the URL ending in `/exec` into `ARCADE_LEADERBOARD_URL`, rebuild, push.

The script creates a **Leaderboard** tab on the first score. After changing the script later,
use **Deploy → Manage deployments → Edit → New version** so the same URL keeps working.

## Running it

Open `index.html` directly in a browser. That's it.

To play on a phone or tablet on the same network, serve the folder and hit the machine's
LAN address from the other device:

```
python -m http.server 8080 --bind 0.0.0.0
```

`--bind 0.0.0.0` matters: without it Python listens on localhost only and other devices get
nothing. Find the host's address with `ipconfig` (Windows) or `ipconfig getifaddr en0` (macOS),
then browse to `http://<that-address>:8080/`.

Any static host works too — GitHub Pages, Netlify, an S3 bucket — since there is no server side.

## Notes

- **High scores are per-origin.** Each device, and each URL you serve from, keeps its own
  records in `localStorage`. Nothing syncs between them.
- **Every game pauses when the tab is hidden** and resumes when it comes back.
- **Full screen** (the fit mode) is how every game opens: it hides the settings and sizes the board to the viewport. The play field keeps a
  fixed 2:3 shape so the physics are identical on every device, which does leave letterboxing
  on a tall phone.
- Reduced-motion preferences are respected: trails, particles and screen shake switch off.

## Installing it

`manifest.webmanifest` plus `sw.js` make this installable: add to home screen and it opens
fullscreen with no browser chrome, and plays with no network at all. The worker is
stale-while-revalidate, so the game opens from cache instantly and a change lands on the
*next* launch.

**It needs a secure context.** Browsers only allow service workers over HTTPS, or on
`localhost`. Served from a plain `http://192.168.x.x` LAN address the registration quietly
does nothing -- the game still runs perfectly, just with no offline support and no install
prompt. To actually install it, use any HTTPS static host (Netlify, Cloudflare Pages, GitHub
Pages) or `localhost` on the machine itself.

Bump `VERSION` in `sw.js` only when you want to force every client to drop its cache;
ordinary edits are picked up by revalidation.

Icons are generated and committed:

```
python tools/make-icons.py
```

## The published copy

`index.html` is canonical. A copy also lives as a Claude Artifact, which supplies its own
`<!doctype>`, `<head>` and base reset and expects page content on its own -- so it needs the
document shell stripped. That is a build step, never a hand edit:

```
python tools/build-artifact.py           # -> dist/artifact.html
python tools/build-artifact.py --check   # fails if dist/ is stale
```

`dist/artifact.html` is committed so the repo always records exactly what was published, and
`--check` catches the two drifting apart. Everything outside the `host-shell` markers in
`index.html` is copied byte for byte, so the only difference between the two files is the
shell the host provides.

Edit `index.html`, rebuild, publish `dist/artifact.html`. Never the other way round.

## Layout

```
index.html                 every game, the menu shell, and all styles
manifest.webmanifest       PWA metadata
sw.js                      offline cache; stale-while-revalidate
icons/                     generated app icons, including maskable
tools/make-icons.py        redraws icons/
tools/build-artifact.py    strips the self-hosted block for the Artifact host
tools/leaderboard.gs       the shared top-5 board: Apps Script for a Google Sheet
dist/artifact.html         generated; the exact bytes last published
```

The games are independent modules behind a small `ARCADE.register(id, {boot, mount,
unmount, snapshot, standard})` contract, plus `ARCADE.begin(id)` when a run starts and
`ARCADE.note(id, score, detail)` when it ends. Only the mounted game runs a `requestAnimationFrame` loop or
responds to keys, so adding a game means registering another module — nothing else
needs to change.
