# Game Design Document: [Project Anvil] - Version 1.0
Date: August 20, 2025
---
## 1. High-Concept Summary
### Game Title: [Project Anvil]
- Genre: City-Builder / Grand Strategy with Third-Person RPG Control.
- Target Audience: Fans of deep simulation games (Dwarf Fortress, RimWorld), grand strategy (Crusader Kings), and action RPGs (Mount & Blade).
- Elevator Pitch: Rebuild a lost dwarven empire by controlling your Dwarf Lord in third-person to explore and fight, while seamlessly switching to a top-down view to build your city and manage your kingdom from a grand strategy map.
- Unique Selling Points (USPs):
 * Genre-Bending Control: Seamlessly transition between hands-on, third-person RPG gameplay and high-level, top-down strategic management.
 * Narrative-Driven Simulation: A compelling campaign story of loss and reclamation provides deep motivation for the city-building and expansion mechanics.
 * Living, Dynamic World: A world that is physically shaped by the player's actions (non-voxel mining) and challenged by emergent events and complex faction politics.
## 2. Core Gameplay Loops
Moment-to-Moment Loop (Player Action):
Explore: Traverse the world in third-person, discovering resources, threats, and points of interest.
Interact: Speak with citizens to assign roles and give direct orders. Engage in real-time combat.
Build: Switch to top-down mode to strategically place buildings and infrastructure.
Strategic Loop (Kingdom Growth):
Manage: Use the City & World Map tables to manage the economy, research new technologies, and conduct diplomacy.
Expand: Send out scouts and armies to explore the world map and claim new territory.
Advance: Overcome internal and external challenges to grow from a small settlement into a mighty empire.
3. Detailed Mechanics
3.1. Hybrid Player Control:
Third-Person Mode: The default view for direct character control, exploration, and combat.
Tactical Combat Mode: A pausable, top-down tactical view for issuing complex orders to allied soldiers during battle.
Top-Down Build Mode: A pausable, top-down view for city planning, triggered by interacting with a Builder citizen.
3.2. Citizen & Role Management:
Citizens are assigned roles (e.g., Builder, Miner, Scholar, Soldier, Hauler) via direct dialogue.
Most roles require specific buildings to be functional.
Dwarven Agriculture: Farming occurs in large caverns illuminated by a magical "Sun Stone," allowing for the cultivation of unique flora and fauna.
3.3. Grand Strategy Tables:
City Management Table: A centralized UI for managing internal city affairs: production queues, job assignments, and resource overviews.
World Map Table: A grand strategy map for managing external affairs: exploration, diplomacy, and military campaigns.
3.4. Resource & Inventory Management:
Logistics Model: Production buildings have small local storage, requiring Haulers to move goods to centralized Stockpiles. Inspired by Tropico.
Player Inventory: The player character has a separate, limited personal inventory.
3.5. Technology Tree:
A research system driven by Scholars working in a Research Building.
Features five branches: Military, Trade, Construction, Resource Gathering, and a late-game Ancient/Lost Tech branch.
3.6. Faction & Diplomacy System:
The world is populated by other factions with unique traits (e.g., Militaristic, Isolationist).
Player relations are managed via a Reputation Score (-100 to +100) affected by diplomatic actions like trade, espionage, and warfare.
3.7. Challenges & Events System:
A dynamic event system that triggers random challenges and opportunities, such as cave-ins, resource discoveries, citizen disputes, or the arrival of refugees.
3.8. Dynamic Terrain System:
The terrain is deformable through mining, using a smoothed mesh system rather than voxels to maintain a stylized, realistic look.
3.9. Save/Load System:
Backend: A robust serialization system that saves the entire game state.
Frontend: A flavorful load game screen depicted as a tavern, where each saved game is represented by the player's custom dwarf character.
4. Story & World
Narrative (Campaign Mode): The player, a dwarven prince/princess, is forced to flee their magnificent home kingdom after a devastating siege. They lead a handful of survivors across the sea to a new, uninhabited land, where they must build a new city from scratch with the ultimate goal of reclaiming their lost homeland.
Art Style: A blend of the grand, geometric, and powerful architecture of Moria (Lord of the Rings) with the stylized realism and rich material detail of Dragon Age.
Sound Direction: A sweeping orchestral score for epic moments, contrasted with the ambient sounds of a living industrial city (hammers, forges, mining echoes) and the atmospheric dread of deep, unexplored caverns.
Gantt Chart / Project Roadmap
This is a high-level roadmap to guide your development.
Start Date: 18th August 2025
Phase 1: Pre-Production & Prototyping (The Vertical Slice)
(Estimated Duration: 6 Weeks)
Task P1.1: Basic Player Controller
Description: Implement third-person character movement (run, jump) and camera controls in a test environment.
Starts: 2025-08-18
Ends: 2025-08-24
Task P1.2: Basic Interaction System
Description: Create a system for the player to trigger an "interact" event on other objects.
Starts: 2025-08-25
Ends: 2025-08-31
Dependencies: P1.1
Task P1.3: Basic Citizen AI & State Machine
Description: Create a single NPC that can switch states (e.g., from 'Idle' to 'Builder') upon interaction.
Starts: 2025-09-01
Ends: 2025-09-14
Dependencies: P1.2
Task P1.4: Top-Down Build Mode
Description: Develop the camera transition to top-down and a basic UI to place one type of building. This is the key technical challenge.
Starts: 2025-09-15
Ends: 2025-09-28
Dependencies: P1.1
Task P1.5: Closing the Loop (AI Tasking)
Description: Connect the systems: placing a building in build mode sends a task to the 'Builder' NPC, who then moves to the site.
Starts: 2025-09-29
Ends: 2025-10-05
Dependencies: P1.3, P1.4
Milestone 1: Vertical Slice Complete - 2025-10-05
Goal: A playable demo proving the core gameplay loop is functional and fun.
Phase 2: Core Systems Production
(Estimated Duration: 16 Weeks)
Task P2.1: Resource & Economy Backend
Description: Build the full system for tracking, storing, and transporting resources (Stockpiles, Haulers).
Starts: 2025-10-06
Ends: 2025-11-09
Dependencies: M1
Task P2.2: Save/Load System (Backend)
Description: Implement the technical backend for serializing and deserializing the game state.
Starts: 2025-10-06
Ends: 2025-11-09
Dependencies: M1
Task P2.3: Technology Tree System
Description: Develop the UI and backend for the research system and the five tech branches.
Starts: 2025-11-10
Ends: 2025-12-14
Dependencies: P2.1
Task P2.4: Basic Combat System
Description: Implement basic third-person combat (player attack) and a simple enemy AI.
Starts: 2025-12-15
Ends: 2026-01-25
Dependencies: P1.1
Milestone 2: Core Systems Playable - 2026-01-25
Goal: A playable build with a functioning economy, progression, and basic combat.
Phase 3: Content & Feature Expansion
(This is an ongoing, long-term phase. These are initial goals.)
Task P3.1: Faction & Diplomacy System
Task P3.2: Challenges & Events System
Task P3.3: Tactical Combat Mode (Advanced)
Task P3.4: World Map Table & Exploration
Task P3.5: Art Asset Production (Characters, Buildings, Environments)
Task P3.6: Audio Production (Music & SFX)


