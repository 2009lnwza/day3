# RPG Text Mode - Task Graph

## Project Overview
Full-featured text-based RPG with turn-based combat, character progression, quest system, NPC interactions, world exploration, and persistent save/load functionality.

## Phase 1: Foundation (Core Game Engine)
- [ ] **Project Setup**: Initialize Python environment, install game framework (TCOD/Pyglet)
- [ ] **Game Loop**: Implement main game loop, input handling, render pipeline
- [ ] **State Management**: Design game state architecture, initialization system

## Phase 2: Character System
- [ ] **Character Model**: Define player character attributes (health, mana, stats, experience)
- [ ] **Character Creation**: Implement character class selection and starting equipment
- [ ] **Character Progression**: Build leveling system, skill trees, stat growth mechanics
- [ ] **Inventory System**: Create item management, equipment slots, weight limits

## Phase 3: Combat System
- [ ] **Combat Engine**: Implement turn-based combat mechanics and action resolution
- [ ] **Damage Calculation**: Build damage formulas, critical hits, status effects
- [ ] **Enemy AI**: Create simple AI for combat behavior and decision-making
- [ ] **Combat UI**: Design clear combat interface with attack options and feedback

## Phase 4: World & Exploration
- [ ] **World Map**: Design dungeon/world layout and tile system
- [ ] **Player Movement**: Implement navigation, collision detection, area transitions
- [ ] **Encounter System**: Build random/scripted encounters with enemies
- [ ] **Environment Interaction**: Add objects, doors, treasures, environmental hazards

## Phase 5: NPC & Quest System
- [ ] **NPC System**: Create NPC models with dialogue and scheduling
- [ ] **Dialogue Trees**: Implement branching dialogue with player choices
- [ ] **Quest Framework**: Build quest tracking, objectives, rewards
- [ ] **Quest Content**: Design 3-5 sample quests with varied objectives

## Phase 6: Persistence & Polish
- [ ] **Save/Load System**: Implement game state serialization (JSON/pickle)
- [ ] **Game Balance**: Tune combat difficulty, loot distribution, progression pacing
- [ ] **Testing**: Unit tests for combat, state transitions, quest logic
- [ ] **Documentation**: Code documentation and player guide
- [ ] **UI/UX Polish**: Improve text formatting, colors, feedback messages

## Dependencies
- Phase 1 → All others (blocks everything)
- Phase 2 ↔ Phase 3 (can proceed in parallel, minimal dependencies)
- Phase 4 → Phase 5 (NPCs need world to exist)
- Phase 5 → Phase 6 (content before polish)

## Milestones
- **M1**: Playable character can move around a simple dungeon
- **M2**: Combat system functional with enemy encounters
- **M3**: Quest system working with at least one complete quest
- **M4**: Full feature set complete and balanced
- **M5**: Release-ready with save/load and all polish
