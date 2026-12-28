# StarCut System

A free second screen for Star Citizen, for Windows. Run it on a spare monitor, a phone or a tablet.

![The Flight page: StarCut's own ship climbing in the middle, with its shields and hull as the frame, and speed, height, fuel, weapons, power and every switch around it](pictures/flight.webp)

> **[Download the latest version](../../releases/latest)**. It's 0.9.8 alpha, about 425 MB. To hear about new ones, choose Watch at the top of this page, then Custom, then Releases.

This is an early test version (alpha). Some things will break, and the best help you can give is to tell us which.

## What it does

- Shows a glowing ship in the middle that banks and climbs the way you fly. The frame round it is your shields and hull, so you can tell which side was hit.
- Puts your speed, height, fuel, weapons and power around it, with a button for each system.
- Follows you when you get out. On foot you're a skeleton made of light, with your heart beating inside and your oxygen, water and food beside it. In a land vehicle you get a car, and on a hover bike the skeleton rides.
- Lets you [pick how you're shown](#your-ship-and-character), separately for on foot, in a ship and in a vehicle.
- Maps Stanton, Pyro and Nyx, and plans a route with each jump and fuel stop.
- Draws the ground you fly over on a planet or moon. Mark good spots, and let it [guide you back to them, or to a cave](#map-the-ground).
- Keeps track of your contracts and reputation, and finds the cargo runs that pay most for your ship.
- Looks up mining rocks, picks ship parts, guns and missiles, and keeps the shopping list.
- Puts the buttons and readings you choose on your phone or tablet. [Drag them there from your PC](#phones-and-tablets) and watch the phone change while you do.
- Listens, if you want it to. Say “Computer, lights off” and it presses that button once, and only if the lights are on. You can also move round the app and [plan a route by voice](#use-it-by-voice).
- Takes your ship's colour, if you want it to, and your armour's when you're on foot. It's off until you turn it on in Settings, under Look.

<p>
<img src="pictures/on-foot.webp" width="49%" alt="The On foot page: a glowing skeleton with its heart lit, and a line from each reading to the part of the body it belongs to">
<img src="pictures/ground.webp" width="49%" alt="The Ground page: the skeleton riding a hover bike, with speed, compass, shields and hull round it">
<img src="pictures/map.webp" width="49%" alt="The map zoomed in on Hurston, with Lorville picked and the places around it named">
<img src="pictures/cargo.webp" width="49%" alt="Best run: the contract and the trade that pay most, with what each one risks">
<img src="pictures/phones.webp" width="49%" alt="Three pages on a phone: Flight with its ship buttons, On foot with the skeleton and your readings, and the Planet map">
<img src="pictures/looks.webp" width="49%" alt="Settings, Look: a picture of every way to be shown on foot, in a ship and in a vehicle">
</p>

![One Flight page in three ship colours, red, blue and green, during a quantum jump](pictures/colours.webp)

## What you need

- Windows 11, or Windows 10 version 2004 or later.
- About 1 GB of free space while it installs.
- Star Citizen, to see your own ship. Without the game it flies a demo, so you can look around first.

## Start it

**[Watch the setup guide](https://youtu.be/En033YcNTls)** on YouTube (5 minutes). It goes through these steps, then shows how to turn on telemetry in Star Citizen so StarCut can read your ship.

1. Download StarCutSystem-Setup and open it. It goes on your Start menu like any other program.
2. Edge may say the file isn't commonly downloaded, because it's new. Point at it in the Downloads list, choose the three dots beside it, then Keep. When it asks if you trust it, choose the arrow beside Delete, then Keep anyway.
3. Windows may say it protected your PC, because the program isn't signed yet. Choose More info, then Run anyway.
4. Follow the short setup. It shows you how to connect to the game.

If you'd rather not install anything, take the zip instead. Unzip it and open StarCutSystem.exe.

## Phones and tablets

![Arrange in the Cockpit: two phones and a tablet beside the PC's own view, each with its number and its own screen](pictures/arrange.webp)

1. Put your phone on the same network as your PC. In StarCut, choose Phone or tablet, turn it on and scan the code with your phone's camera.
2. In the Cockpit, choose Arrange. Your phones and tablets show beside the PC's view.
3. Drag a section onto one. It changes on the phone while you drag.

Each device has a number, so you can tell two the same apart. Show numbers puts it up big on all of them.

Close your phone and its screen is still there when you open it again. If it's ever lost, press the small square button beside that phone in Arrange. That's the phone's own code. Save the picture and scan it as often as you like. Keep it to yourself, because anyone on your network who has it can get in. If somebody does, choose Make a new code. That puts out whoever used the old one, your phone too, so scan the new one with it. If your PC gets a new address on your network, you'll need a new picture.

This part is new, and so far we've only tried it with pretend phones and tablets. Please tell us how it goes on yours.

## Map the ground

![The Planet map: height lines and shading for the ground flown over on Daymar, a ship being guided to a mining spot, and the nearest caves listed beside it](pictures/planet-map.webp)

Open Map, then Planet map. As you fly low over a planet or moon, StarCut draws the ground under you with height lines and a numbered grid. The globe shows how much of that world you've covered.

1. Sitting in your ship, press Enter, type `/showlocation` and press Enter. That copies where you are.
2. In StarCut, press Read my position.
3. Fly low, under about 450 metres. Read your position again now and then, because its idea of where you are slowly drifts.

Press anywhere on the map to add a marker, then Guide me there to be pointed to it. Caves work the same way: choose Caves for the nearest ones. StarCut knows 779 of them, on 21 planets and moons in Stanton and Pyro. Players found them and wrote them down, the last on 25 October 2026, so some may have moved since.

Scan fills in the ground beside where you've been, and finds what's marked within 5 km. What it fills in is a guess, so it's drawn with dashed lines.

To be followed on foot too, tick Follow me on foot. The game doesn't send where you are on foot, but it can print it on its own screen, and StarCut reads it there. Press `~` in the game, type `r_DisplayInfo 2` and press Enter, each time you start it. The game has to be in Borderless Window. With this on, StarCut also draws the ground from up to about 5 km up.

So far we've only tested the map with pretend flights, and the reading with pictures, not in the game. Please tell us how far out it is.

## Use it by voice

![The map after saying “set a route from Orison to Lorville”: the route drawn from Crusader to Hurston, with each jump and how long it takes](pictures/voice.webp)

Voice control is off to start with. Open Settings, then Voice, tick Listen to my commands, and choose Hands free under How it listens. Then try these:

- “Computer, Cockpit” takes you to that tab. So do “Telemetry”, “Map”, “Jobs”, “Upgrades” and “Setup”.
- In the Cockpit, “change view” goes to the next view. “Spacecraft”, “pilot's view” and “flight path” pick one, “actions” shows your buttons and “map” shows the map.
- “Computer, set a route from Orison to Lorville” plans it on StarCut's own map. The game doesn't let apps set its marker.
- “Computer, nearest cave” points you to one, and says how far it is and which way, once it knows where you are.
- “Computer, landing gear down” presses that button in the game.

Once you've asked for something in the app, you have about 8 seconds to ask for the next thing without “Computer”. Buttons in the game always need it.

Settings, under Voice, lists everything you can say. Press one to add your own words for it, typed or spoken. If you say them, they can be in any language. A bar there shows that your microphone is working, and Show the words it heard writes out what StarCut made of you.

Moving round the app and routes are new, and so far we've only tested them with computer-made voices. Of 528 ways to ask for a route, 491 were right and none were wrong, and it asked about the rest. Please tell us how it hears you.

## Your ship and character

The skeleton, spacecraft, car and hover bike are StarCut's own. We drew them from scratch, so nothing in them comes from the game. The one spacecraft stands for every ship, with your ship's real name underneath.

To pick something else, open Settings, then Look. On foot you can have the skeleton, its outline, or rings round your heartbeat. In a ship or a vehicle you can have the shape, the view from your seat, or the path you've taken. The button under the view changes it too. A phone or tablet follows the PC until you pick one on it.

When you drive, the game only tells StarCut which seat you're in. So a land vehicle has no speed, height or damage on the screen, and the car stands still. We worked that out from recordings of an Ursa and a Storm. Nobody has tried a hover bike yet, so please tell us if yours shows the wrong thing.

The real ships, armour and company logos belong to Cloud Imperium, so they aren't in the download, and companies show their initials. For 14 ships you can add the official models yourself. They're free, and Settings, under Look, shows how.

The pictures on this page are from a new download, playing its demo flight.

## Tell us what breaks

1. In StarCut System, open Settings, then About, and choose Save a problem report. It puts a zip on your Desktop with the version, your settings and any crash notes. Your Windows name is taken out.
2. [Report the problem here](../../issues/new/choose) and drag that zip into the form. You need a free GitHub account.

Everyone can read what you post there, so leave out anything private.

## Your data

StarCut System reads the game's telemetry link, its log and your key bindings, all on your own PC. It doesn't send them to us or anyone else. If you pair a phone or tablet, your PC sends it what the screen shows. Voice control is off until you switch it on. Then your own PC works out the words, and the sound isn't saved or sent anywhere. Lists of ships, guns, jobs and places come from the Star Citizen Wiki and UEX, and the caves from Citizen-Navigator on GitHub. Those requests say nothing about you.

Read my position looks on your clipboard for the line the game copies, and takes nothing else. It only looks when you ask, unless you tick Read it by itself when I type it. When you connect to the game, StarCut looks there for the passphrase too, for two minutes at most.

Follow me on foot looks at the corner of the game's screen about once a second, and takes where you are and which way you're facing. It's off until you tick it, and the picture isn't saved or sent.

For a question about your data, or anything you'd rather not post in public, [send us a private message here](../../security/advisories/new). Only we can read it.

## Good to know

- The link to a phone or tablet isn't encrypted. Use it at home, not on public Wi-Fi.
- StarCut only draws ground you've already flown over, so keep looking out of the window.
- Reputation ranks, route times and fuel are estimates.
- Menus and most headings come in English, German, French, Spanish and Italian. The rest is in English for now.
- StarCut System is free, and it stays free.

## Notice

Unofficial fan app. Not endorsed or supported by Cloud Imperium Games or Roberts Space Industries. Star Citizen®, Roberts Space Industries® and Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC.
