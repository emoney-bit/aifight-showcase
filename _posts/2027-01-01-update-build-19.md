---
title: Build 19 with more frames on Epic and health that comes back with a dropped card
summary: On a 1440p screen, Epic ran about a third faster in our measurements, and dropping a card that costs max health now gives that health back.
image: /media/updates/build-19/market.jpg
date: 2027-01-01
permalink: /build-19/
---

Build 19 is a small one, the day after Build 18. The game runs faster on large screens, and a card that costs health now gives it back when you drop it. Everybody in a crew needs Build 19, older builds can't join.

<div class="shots">
<figure><img src="{{ '/media/updates/build-19/market.jpg' | relative_url }}" alt="A Piromancer stands in the food market at night: lit noodle stalls, strings of paper lamps and wet ground" width="1600" height="900"><figcaption>The food market on Epic</figcaption></figure>
<figure><img src="{{ '/media/updates/build-19/card.jpg' | relative_url }}" alt="The build screen with Critical Mass chosen: dropping it takes max health from 75 back to 100" width="1600" height="900"><figcaption>Critical Mass costs 25 health, until you drop it</figcaption></figure>
<figure><img src="{{ '/media/updates/build-19/light.jpg' | relative_url }}" alt="A Piromancer in front of a trail of blue fire on dark ground, small glowing embers drifting above it" width="1600" height="900"><figcaption>Embers over a Piromancer's fire trail</figcaption></figure>
</div>

### Better

- **Epic is faster on large screens.** On a 1440p screen the game now draws the picture at 83 % and scales it up, with light and fog worked out a little more coarsely. In still pictures we saw no difference, except slightly rougher lines far away in the first instant after a quick turn. On a 1080p screen the picture is still drawn in full. On our test PC (RTX 5070, 2560 x 1440) the food market went from 92 to 123 frames a second and the train station from 81 to 113.
  We measured this before the new effects went in.
- **You don't have to set anything** if the game chose your graphics quality: it chooses again at the first start. If you changed the graphics settings yourself, your resolution scale stays as it is. To get the new one, go to Settings > Graphics, choose another preset, then Epic again, and press APPLY.
- **Fires, launcher blasts and large falling machines light up the room,** on High and Epic.
- **Embers swirl up** after fires and blasts and burn out one by one, on High and Epic.

### Fixed

- **Cards that cost max health, such as Critical Mass:** when you drop one, you get back its 25 max health and 25 health with it. Until now only the maximum came back, and you stood there hurt. Whoever picks the card up pays the 25. That can't knock anybody down: with too little health you keep 1, and dropping the card again then only gives back what it took.

### Did you know?

- **The game can tell you what slows it down.** Settings > Graphics > **Show frame rate** puts a small counter on your screen. Under 60 frames a second it can also say whether your processor or your graphics card is the limit. After a slow stretch, the same page tells you what to lower.
- **You can catch the disc of the Backspin,** a gun from the shard shop. It comes back to you after its round through the machines. Look towards it when it arrives, and it is back in the gun at once, without a reload. Look away, and it breaks.

### In testing, not in the game yet

- A version for the Steam Deck. Nobody has started it on a real one yet
- New sounds for the cards

### Getting this build

Your progress from Builds 11 to 18 comes along, there is nothing to copy.

- **You have Build 18?** Close the game and start **AIfight_Launcher.exe**. It brings in Build 19 and starts it. AIfight.exe starts the game without looking for a newer build.
- **Still on Build 17, and its AIfight.exe is there?** Start it once more, and it brings in Build 19. From then on, start AIfight_Launcher.exe.
- **Your virus scanner removed the launcher, or you have Build 16 or older?** Then get Build 19 by hand. Please leave the scanner on and don't bring the old file back.

**What we have not tried yet:** no person has played this build, only our test scripts. We measured the speed on one PC, playing alone with 6 to 9 machines, not in a big fight with a full crew. Tell us whether Epic looks as sharp as before when you move, and how fast it runs for you.

353 automatic tests pass on Build 19. [See the history of every build.]({{ '/builds/' | relative_url }})
