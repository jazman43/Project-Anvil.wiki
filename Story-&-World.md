4. Story & World
- Narrative (Campaign Mode): The player, a dwarven prince/princess, is forced to flee their magnificent home kingdom after a devastating siege. They lead a handful of survivors across the sea to a new, uninhabited land, where they must build a new city from scratch with the ultimate goal of reclaiming their lost homeland.
- Art Style: A blend of the grand, geometric, and powerful architecture of Moria (Lord of the Rings) with the stylized realism and rich material detail of Dragon Age.
- Sound Direction: A sweeping orchestral score for epic moments, contrasted with the ambient sounds of a living industrial city (hammers, forges, mining echoes) and the atmospheric dread of deep, unexplored caverns.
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