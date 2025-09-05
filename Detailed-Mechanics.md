## 3. Detailed Mechanics
---
### 3.1. Hybrid Player Control:
 - Third-Person Mode: The default view for direct character control, exploration, and combat.
 - Tactical Combat Mode: A pausable, top-down tactical view for issuing complex orders to allied soldiers during battle.
 - Top-Down Build Mode: A pausable, top-down view for city planning, triggered by interacting with a Builder citizen.
### 3.2. Citizen & Role Management:
 - Citizens are assigned roles (e.g., Builder, Miner, Scholar, Soldier, Hauler) via direct dialogue.
 - Most roles require specific buildings to be functional.
 - Dwarven Agriculture: Farming occurs in large caverns illuminated by a magical "Sun Stone," allowing for the cultivation of unique flora and fauna.
### 3.3. Grand Strategy Tables:
 - City Management Table: A centralized UI for managing internal city affairs: production queues, job assignments, and resource overviews.
 - World Map Table: A grand strategy map for managing external affairs: exploration, diplomacy, and military campaigns.
### 3.4. Resource & Inventory Management:
 - Logistics Model: Production buildings have small local storage, requiring Haulers to move goods to centralized Stockpiles. Inspired by Tropico.
 - Player Inventory: The player character has a separate, limited personal inventory.
### 3.5. Technology Tree:
 - A research system driven by Scholars working in a Research Building.
 - Features five branches: Military, Trade, Construction, Resource Gathering, and a late-game Ancient/Lost Tech branch.
### 3.6. Faction & Diplomacy System:
 - The world is populated by other factions with unique traits (e.g., Militaristic, Isolationist).
 - Player relations are managed via a Reputation Score (-100 to +100) affected by diplomatic actions like trade, espionage, and warfare.
### 3.7. Challenges & Events System:
 - A dynamic event system that triggers random challenges and opportunities, such as cave-ins, resource discoveries, citizen disputes, or the arrival of refugees.
### 3.8. Dynamic Terrain System:
 - The terrain is deformable through mining, using a smoothed mesh system rather than voxels to maintain a stylized, realistic look.
### 3.9. Save/Load System:
 - Backend: A robust serialization system that saves the entire game state.
 - Frontend: A flavorful load game screen depicted as a tavern, where each saved game is represented by the player's custom dwarf character.
