MANEUVER — 30-Day Game Development Challenge
Project: A professional, browser-first 2.5D vehicle simulation gaming platform developed under Codeless Technologies.

Game modes:
- WideLoad: Oversized cargo transportation and precision delivery.
- Pushback: Aircraft ground handling, towing and precision positioning.
Development approach: AI-assisted software development, Blender MCP-assisted 3D modelling, reusable modular assets, shared simulation engine and scenario-based gameplay.

The goal is to complete a publicly playable MVP within 30 days, including both game modes, multiple vehicles, realistic-looking environments, scoring, replay recording and the ability to create gameplay content for Instagram.

Since you are completely new to game development, this roadmap will follow a dependency-based approach. We will complete and test each component before building the next one.

A professional-looking, limited-scope game is a reasonable 30-day target with substantial daily effort and AI assistance. A fully realistic, commercially polished simulator is not. Blender MCP can accelerate modelling, but physics development, integration, optimisation and testing will still require significant work.
1. Final product vision
M A N E U V E R
Every centimetre matters.









WIDELOAD
Heavy transportation










PUSHBACK
Airport operations


10
WideLoad levels
10
Pushback levels
1
Shared engine


The visual references throughout this plan represent the intended art direction, not screenshots of a completed game.
2. Scope of the 30-day release
Component	Target
Game modes	2
Total playable levels	20
Truck variants	2
Trailer variants	3
Fixed cargo modules	8
Aircraft variants	6
Airport tug variants	2
Environment kits	5
Camera modes	3
Controls	Keyboard + touchscreen
Physics	Ground-based vehicle simulation
Game graphics	Low-poly, realistic 3D
Replay recording	Included
Incident detection	Included
Leaderboard	Basic
Daily challenges	Included
Instagram content creation	Manual replay recording initially
Distribution	Web application / PWA

We will target six aircraft initially, within your requested range of five to ten. More aircraft can be introduced without changing the architecture.

The most important architectural rule is that vehicles, cargo, roads, buildings, aircraft, equipment and scenarios must be independent reusable modules.
3. Master asset inventory — everything we need to build
Before starting the 30-day challenge, we need to define our complete asset library. Blender will be used to create these assets, while TypeScript will control their behaviours.
A. Heavy transportation vehicles










American heavy-duty truck











European heavy-duty truck











Standard flatbed trailer











Low-loader trailer











Extendable trailer











Two airport tug variants


Each truck should contain the following model components.
Category	Individual elements
Cabin	Body, doors, windows, windshield, mirrors
Chassis	Frame, fuel tanks, battery box, steps
Front	Grille, bumper, headlights, indicators
Wheels	Tyres, rims, hubs, wheel nuts
Mechanical	Axles, fifth wheel, hitch, exhaust
Rear	Brake lights, mudguards, number plate
Trailer	Deck, frame, landing legs, axles
Accessories	Reflectors, warning signs, safety markings
Details	Visible bolts, screws, handles and brackets

Small details such as screws and bolts should use textures or shared low-poly geometry where possible. We don't want hundreds of unnecessary individual meshes reducing mobile performance.
B. Fixed cargo modules
Every cargo is a reusable 3D object with its own dimensions, weight configuration, collision boundary and mounting position.










Transformer











Turbine blade











Modular house











Yacht











Excavator











Industrial tank











Bridge beam











Machinery crate


These cargo modules remain attached to their trailers during gameplay. Loading, unloading, straps breaking and cargo falling are excluded from the initial version because they would require additional physics.
C. Aircraft library
We should create generic aircraft inspired by common aircraft categories, rather than reproduce branded aircraft liveries.










Business jet











Regional turboprop











Regional jet











Narrow-body jet











Wide-body jet











Super-heavy jet


Each aircraft will have its own:
- Fuselage, cockpit windows, passenger windows and doors.
- Wings, flaps, engines, engine nacelles and tail assembly.
- Nose landing gear, main landing gear, wheels and struts.
- Nose gear attachment point for the tug.
- Accurate collision shapes for wings and fuselage.
- Configurable weight, dimensions, rolling resistance, turning behaviour and tug compatibility.
The differences in gameplay will come from these physical characteristics, not merely their appearance.
D. Environment asset library










Industrial kit











Residential kit











Mountain and rural kit











Harbour kit









steamcommunity.com


Airport kit


Asset group	Objects to create
Road infrastructure	Straight roads, junctions, curves, hairpin bends, road markings
Road accessories	Kerbs, bollards, barriers, cones, speed bumps
Street furniture	Streetlights, signs, benches, bins
Vegetation	Grass patches, bushes, small plants, trees
Industrial buildings	Warehouses, loading bays, workshops, factories
Industrial objects	Pallets, crates, containers, pipes, drums
Residential buildings	Houses, compound walls, fences, garages
Mountain scenery	Rocks, slopes, cliffs, guardrails
Harbour	Docks, warehouses, boats, water surfaces
Airport buildings	Terminal, hangar, gates, control tower
Airport equipment	Baggage carts, stairs, jet bridges, service vehicles
Airport markings	Stand markings, taxi lines, stop lines, safety zones
Visual details	Drains, manholes, dirt patches, tyre marks, road cracks

All objects will be stored in an asset library. We assemble levels from these assets instead of modelling 20 completely independent environments.

4. The complete level system
WideLoad — 10 levels
The levels will progressively introduce new gameplay mechanics while reusing previously created assets.
Level	Challenge	Cargo	Environment	Objective
01	First Delivery	Machinery crate	Industrial yard	Drive to destination
02	Perfect Parking	Machinery crate	Industrial yard	Reverse into loading bay
03	Heavy Turn	Transformer	Factory	Navigate a 90° turn
04	Construction Run	Excavator	Construction yard	Avoid obstacles
05	Narrow Passage	Industrial tank	Industrial streets	Pass through tight gaps
06	Moving House	Modular house	Residential streets	Avoid walls and buildings
07	Harbour Delivery	Yacht	Harbour	Navigate a restricted entrance
08	Mountain Haul	Bridge beam	Mountain-themed roads	Complete hairpin turns
09	The Impossible Turn	Turbine blade	Countryside	Manage extreme cargo length
10	Master Hauler	Turbine blade	Combined industrial route	Complete delivery and precision parking

WideLoad difficulty progressionBeginnerIntermediateExpert

Mountain levels will initially use flat driving surfaces with decorative elevation, because true uphill and downhill vehicle physics are beyond the planned MVP.
Pushback — 10 levels
Level	Aircraft	Challenge
01	Business jet	Straight aircraft towing
02	Business jet	Precision hangar parking
03	Regional turboprop	Basic 45° pushback
04	Regional jet	Standard 90° pushback
05	Narrow-body jet	Airport gate departure
06	Narrow-body jet	Congested aircraft stand
07	Wide-body jet	Restricted wing clearance
08	Wide-body jet	Long-distance towing
09	Super-heavy jet	Large aircraft pushback
10	Super-heavy jet	Precision positioning in a crowded apron

Aircraft physics configuration
The following values are illustrative gameplay parameters for our fictional aircraft classes, not certified aircraft specifications or operational towing instructions.
Aircraft	Weight	Wingspan	Length	Game speed limit
Business jet	15 t	17 m	20 m	12 km/h
Turboprop	23 t	27 m	27 m	10 km/h
Regional jet	45 t	29 m	35 m	9 km/h
Narrow-body	75 t	36 m	39 m	8 km/h
Wide-body	220 t	64 m	65 m	6 km/h
Super-heavy	400 t	80 m	73 m	5 km/h

Higher weight will affect acceleration and stopping distance in our simplified physics model. Larger wheelbase and wingspan will affect turning and clearance.

We will also implement two connection types: conventional towbar and simplified towbarless coupling. Each tug will have a supported aircraft compatibility range.

5. Complete 30-day development roadmap
30-day challenge tracker

0/30 days



DAY01
DAY02
DAY03
DAY04
DAY05
DAY06
DAY07
DAY08
DAY09
DAY10
DAY11
DAY12
DAY13
DAY14
DAY15
DAY16
DAY17
DAY18
DAY19
DAY20
DAY21
DAY22
DAY23
DAY24
DAY25
DAY26
DAY27
DAY28
DAY29
DAY30


Foundation

WideLoad

Environments

Pushback

Platform

Release


DAY 1 — FOUNDATIONProject setup and game design
Task checklist[ ] Create the Git repository
[ ] Install and verify Blender, Node.js, Git and Blender MCP
[ ] Create React + TypeScript + Vite project
[ ] Install Three.js, Rapier 2D and testing tools
[ ] Document game rules, controls, units and art direction
[ ] Test MCP by creating and exporting a simple cube

Expected deliverable

Working project, Blender connection test and design specification

Mandatory completion test

A Blender-created GLB model loads successfully in the browser.
Mark day complete Previous
Next day 
 Copy complete 30-day roadmapSelect any day to view its detailed tasks. Checklist progress is interactive within this view; retain a separate project tracker for durable progress.
Roadmap overview
Sequential development plan. The next phase begins only after its prerequisites pass testing.
Major milestones
Day	Milestone
3	Development and modelling pipeline ready
8	First functional truck gameplay
10	Complete cargo library
15	WideLoad fully playable
19	Aircraft pushback physics ready
22	Both game modes fully playable
26	Replay and marketing content system ready
29	Release candidate tested
30	Public launch


6. Game engine architecture
We should treat this project as a modular software engineering product, rather than a collection of individually coded game scenes.
MANEUVER
React · TypeScript · Vite

WideLoad
Truck physics controller

Pushback
Aircraft physics controller



Core simulation engine
Game loop


Input system


Vehicle movement


Articulation


Collision system


Scene loader


Game events


Scoring


Replay system





3D graphics
Three.js / WebGL

2D simulation
Kinematics / Rapier 2D

Asset library
Blender MCP / GLB

Online services
FastAPI / PostgreSQL



Three.js is suitable for our rendering layer, with Rapier available for 2D and 3D physics integration. For our specific 2.5D design, I recommend custom vehicle kinematics combined with Rapier 2D collision queries, rather than running a complete 3D mechanical simulation. 
threejs.org

Final technology decisions
Layer	Technology
Language	TypeScript
UI	React
Build tool	Vite
Rendering	Three.js
React integration	React Three Fiber
Physics	Custom kinematics + Rapier 2D
Modelling	Blender
AI modelling	Blender MCP
Modelling scripts	Python / bpy
Asset format	GLB
State management	Zustand
Local database	IndexedDB
Backend	FastAPI
Online database	PostgreSQL
Unit testing	Vitest
Browser testing	Playwright
Screen recording	OBS Studio
Video processing	FFmpeg
Source control	Git / GitHub
Deployment	Static frontend hosting + API server


7. How the reusable module system works
This is one of the most important features you requested. A cargo, vehicle or environment should be created once and reused throughout the game.
Interactive scenario configurator
Illustration of how different modules combine to create gameplay.TruckAmerican

CargoTurbine blade

EnvironmentIndustrial

ObjectiveSharp turn


Selected scenario
Turbine blade

 Copy scenario configurationConcept visualisation only. Actual combinations will require clearance and trailer compatibility validation.
Even with two trucks, eight cargos, four environment kits and four objective types, we have 256 theoretical combinations before considering route variations.

Not every combination will be valid or enjoyable, but this shows why modular development is more valuable than manually building every individual level.

8. Blender MCP development workflow
The community Blender MCP implementation allows AI clients to manipulate Blender scenes, execute Blender Python code and work with imported assets. It is not an official Blender Foundation product. 
GitHub+1


For every object — whether it is a truck, aircraft, streetlight or small plant — we should follow the same workflow.
01

Define the asset
Dimensions, reference, purpose and required components.


02

Generate through Blender MCP
Create geometry, reusable parts and materials.


03

Inspect the model
Check visual quality from multiple angles.


04

Prepare game attachment points
Origins, wheel pivots, hitches and cargo sockets.


05

Optimise
Remove hidden geometry and simplify materials.


06

Define physics metadata
Collision shapes, dimensions, mass and behaviour.


07

Export
Save editable BLEND and runtime GLB files.


08

Integrate and test
Load inside the actual browser game before approving.


Universal MCP asset creation prompt
We will use this template repeatedly throughout the project.
You are the technical 3D artist for MANEUVER, a realistic low-poly 2.5D browser-based vehicle simulation game.

Use the connected Blender MCP tools to create the requested asset directly inside Blender.

Asset name: [ASSET NAME]
Asset category: [VEHICLE / CARGO / ENVIRONMENT / AIRCRAFT / PROP]
Dimensions: [REAL-WORLD DIMENSIONS]
Required components: [COMPONENT LIST]

Technical requirements
1. Use metric units, with one Blender unit representing one metre.
2. Maintain consistent asset orientation and coordinate conventions.
3. Use realistic proportions and a professional low-poly visual style.
4. Create separate named objects only where animation or independent movement is necessary.
5. Include appropriate attachment points, wheel pivots and object origins.
6. Use simple reusable PBR-compatible materials.
7. Avoid excessive geometry, hidden internal faces and unnecessary textures.
8. Use generic designs without unlicensed company logos.
9. Create simplified collision geometry or corresponding collision metadata.
10. Apply object transforms appropriately and inspect normals.
11. Inspect the completed asset from top, front, side and isometric views.
12. Save an editable Blender project and export a game-ready GLB model.
After completing the asset, provide:
- List of created objects.
- Overall dimensions.
- Triangle count.
- Material count.
- Attachment point names and positions.
- Exported file locations.
- Any limitations or remaining corrections.
Do not proceed to the next asset until the current asset has been inspected and approved.




Your ChatGPT subscription and MCP connection can help substantially, but we must verify that your particular MCP setup can execute Blender commands and export files on Day 1. I have not tested your local connection.

9. Visual quality and performance standards
We should target realistic miniature environments rather than photorealistic AAA graphics.






















14














Proposed starting asset budgets
Asset	Triangle budget
Traffic cone	50–150
Bollard	50–200
Small plant	50–300
Tree	300–1,200
Streetlight	200–600
House	500–2,000
Warehouse	800–3,000
Truck tractor	8,000–15,000
Trailer	3,000–8,000
Cargo	500–8,000
Airport tug	3,000–8,000
Aircraft	10,000–25,000

These are flexible engineering budgets, not mandatory industry standards.
Performance targets
Desktop target60 FPS
Normal graphics settings

Mobile minimum target30 FPS
Reduced graphics settings

Initial download target10 MB
Load remaining assets on demand

Physics updates60 Hz
Fixed simulation timestep


Your Ubuntu laptop with Intel Iris graphics and 16 GB RAM should be suitable for this development approach. However, actual performance must be benchmarked before approving the game assets.

10. Complete project directory structure
maneuver/
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── engine/
│   │   │   ├── core/
│   │   │   ├── physics/
│   │   │   ├── collision/
│   │   │   ├── input/
│   │   │   ├── camera/
│   │   │   └── events/
│   │   ├── vehicles/
│   │   │   ├── trucks/
│   │   │   ├── trailers/
│   │   │   ├── aircraft/
│   │   │   └── tugs/
│   │   ├── modes/
│   │   │   ├── wideload/
│   │   │   └── pushback/
│   │   ├── environments/
│   │   ├── scenarios/
│   │   ├── rendering/
│   │   ├── scoring/
│   │   ├── replay/
│   │   ├── audio/
│   │   └── ui/
│   │
│   └── public/
│       ├── assets/
│       │   ├── trucks/
│       │   ├── trailers/
│       │   ├── cargo/
│       │   ├── aircraft/
│       │   ├── tugs/
│       │   ├── roads/
│       │   ├── buildings/
│       │   ├── vegetation/
│       │   ├── props/
│       │   └── sounds/
│       └── scenarios/
│
├── blender/
│   ├── source/
│   │   ├── vehicles/
│   │   ├── cargo/
│   │   ├── aircraft/
│   │   └── environments/
│   ├── materials/
│   ├── scripts/
│   └── references/
│
├── backend/
│   ├── app/
│   ├── api/
│   ├── database/
│   ├── challenges/
│   └── leaderboard/
│
├── tests/
├── docs/
│   ├── GAME_DESIGN.md
│   ├── ARCHITECTURE.md
│   ├── ASSET_STANDARD.md
│   ├── PHYSICS.md
│   ├── LEVEL_DESIGN.md
│   ├── ROADMAP.md
│   └── PROGRESS.md
│
└── marketing/
    ├── replays/
    ├── clips/
    └── templates/


11. Roles and responsibilities
Although you are developing this individually, we should divide the work as if we had a professional gaming studio.
Role	Responsibility	Assistance
Game director	Product decisions and gameplay vision	You
Game designer	Rules, challenges and difficulty	ChatGPT + you
Technical architect	Engine and module architecture	ChatGPT + you
3D artist	Vehicle, cargo and environment assets	Blender MCP
Technical artist	Materials, pivots and optimisation	Blender MCP + you
Physics programmer	Movement and collision systems	AI coding assistant
Gameplay programmer	Objectives, scoring and progression	AI coding assistant
Level designer	Scenario layout and obstacle placement	ChatGPT + Blender MCP
UI/UX designer	Menus, controls and gameplay HUD	AI-assisted development
Backend engineer	Daily challenges and leaderboard	AI coding assistant
QA engineer	Testing and physics validation	Automated tests + you
Marketing editor	Gameplay clips and Instagram content	OBS / FFmpeg + you
Release engineer	Deployment and performance	AI-assisted development

The advantage is that you can switch between these roles on a planned schedule instead of trying to learn all aspects of game development simultaneously.
12. Daily working routine
I would allocate approximately six focused hours per day for this challenge.
Daily six-hour development schedule

Learning

30 min


Planning & prompting

30 min


Development

3 hours


Testing & corrections

90 min


Documentation & Git

30 min




Total planned effort
180 hours


At the end of every day:
- Test the completed functionality inside the actual game.
- Save the Blender source files and exported models.
- Commit changes to Git.
- Update PROGRESS.md.
- Record a short video or screenshot of the day's achievement.
- Document unresolved problems before moving forward.
This last step also allows us to create a 30 Days of Building a Game Instagram series before MANEUVER is officially launched.

13. Strict development completion rules
We should not consider a component complete merely because ChatGPT generated the code or Blender MCP created the model.
Definition of done

0/10 passed
[ ] The asset is visually correct.
[ ] Dimensions and orientation are correct.
[ ] Attachment points and pivots work correctly.
[ ] Collision boundaries match gameplay requirements.
[ ] The asset has been exported and loaded into the browser.
[ ] The component performs correctly during gameplay.
[ ] No critical errors remain in the browser console.
[ ] Performance is acceptable on target devices.
[ ] Source files and configuration are saved.
[ ] Changes are committed to Git.

Component requires further validation before approval.Reset for next component
14. Estimated budget
Requirement	Initial cost
Existing ChatGPT subscription	Already available
Blender	₹0
Community Blender MCP	₹0
Three.js and Rapier	₹0
React and TypeScript	₹0
Git and GitHub	₹0
OBS Studio	₹0
FFmpeg	₹0
Basic frontend hosting	₹0 on suitable free tier
Backend and database	₹0–₹1,500/month initially
Optional domain	₹800–₹1,500/year
Optional external 3D assets	₹0–₹5,000

These are indicative planning costs. Free hosting limits, asset generation services and production traffic can introduce additional costs.
15. What if we cannot finish everything in 30 days?
Because you're new to game development, we need a priority system that protects the launch.
Priority	Features
P0 — Mandatory	Working truck and aircraft physics, collisions, controls, both game modes, completable levels
P1 — Important	All 20 levels, six aircraft, eight cargos, replay recording, local scores
P2 — Desirable	Global leaderboard, daily challenges, cinematic cameras
P3 — Post-launch	Automatic video export, advanced damage, additional aircraft, mobile app stores, multiplayer

If development falls behind, reduce the number of assets or levels before sacrificing physics quality. Launching with six excellent WideLoad levels and five excellent Pushback levels is better than launching with twenty poorly functioning levels.

We should also keep global leaderboard scores provisional until we introduce stronger replay verification and anti-cheat measures.

16. Final deliverable on Day 30
MANEUVER v1.0
Target public MVP · Codeless Technologies









WIDELOAD
10 planned levels










PUSHBACK
10 planned levels


20
Scenarios
8
Cargo types
6
Aircraft
2
Trucks
3
Trailers
2
Tugs
5
Environment kits
3
Camera modes
1
Game platform


Shared physics infrastructure · Modular assets · Daily challenges · Replay-based marketing

My recommendation is to follow this roadmap as our master development specification. Each day should become an individual development session where we discuss the requirements, generate the necessary code or Blender MCP prompts, inspect the output, test it and approve the completed work.

We should not ask the AI to generate the entire game in one enormous prompt. That will make debugging and maintenance unnecessarily difficult.

One asset at a time. One system at a time. One verified milestone at a time.

That is how we can turn MANEUVER from a concept into a maintainable, expandable gaming product, even without previous game development experience.