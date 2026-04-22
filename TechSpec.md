# RPG Text Mode - Technical Specification

## 1. System Architecture

### Core Components
- **Game Engine**: Main game loop managing state transitions and rendering
- **Game State Manager**: Singleton managing game state, save/load functionality
- **Entity System**: Player, enemies, NPCs, items as entities with common attributes
- **Combat Engine**: Turn-based combat resolver with damage calculation
- **World System**: Map layout, movement, collision detection, encounters
- **Quest Engine**: Quest tracking, objective validation, reward distribution
- **UI/Render Layer**: Text-based display, menu system, information panels

### Design Patterns
- **MVC Pattern**: Separate game logic (models) from display (views)
- **Entity-Component System**: Modular entity attributes and behaviors
- **State Machine**: Game modes (exploration, combat, dialogue, menu)
- **Observer Pattern**: Events for damage, level-up, quest completion

## 2. Technology Stack
- **Language**: Python 3.9+
- **Game Framework**: TCOD (libtcod) for console rendering or Pyglet
- **Serialization**: JSON for human-readable save files
- **Testing**: pytest for unit tests
- **Code Quality**: Type hints, black formatting, flake8 linting

## 3. Data Models

### Character
```
- name, class, level, experience
- health, mana, stamina (current/max)
- attributes (strength, dexterity, constitution, intelligence, wisdom, charisma)
- skills, perks, ability set
- inventory (items, equipment slots)
- quest_log, completed_quests
```

### Enemy/NPC
```
- name, type (boss, minion, NPC)
- stats (health, mana, attributes)
- loot_table, dialogue_tree
- ai_behavior, schedule (NPCs only)
- faction, relationship_with_player
```

### Item
```
- name, type (weapon, armor, consumable, quest_item)
- rarity, level_requirement
- stats (damage, defense, bonuses)
- weight, value, stackable
```

### Quest
```
- id, title, description
- objectives (list of conditions)
- rewards (exp, gold, items)
- giver, status (active, completed, failed)
- quest_chain (prerequisites)
```

## 4. Combat System

### Turn Structure
1. Player selects action (attack, skill, item, defend, flee)
2. Enemy AI selects action
3. Resolve actions (damage, effects, state changes)
4. Update UI and check for combat end (victory/defeat)

### Damage Formula
```
base_damage = weapon_damage + strength_bonus
final_damage = base_damage * (1 + crit_chance) - enemy_defense
```

### Status Effects
- Poison, bleed, burn, stun, freeze, sleep, charm, curse

## 5. Game State Persistence

### Save File Format (JSON)
```json
{
  "player": { ... },
  "world_state": { ... },
  "quests": [ ... ],
  "npcs": [ ... ],
  "playtime": 0,
  "timestamp": "2026-04-22T12:00:00"
}
```

### Save Locations
- Default: `saves/slot_1.json`, `saves/slot_2.json`, `saves/slot_3.json`
- Auto-save: `saves/autosave.json` (after key events)

## 6. Content Requirements

### Minimum Content
- **World**: 3-5 interconnected dungeon levels/areas
- **Quests**: 5-10 quests (mix of combat, collection, escort)
- **NPCs**: 8-10 NPCs with dialogue and quests
- **Items**: 30+ unique items (weapons, armor, consumables)
- **Enemies**: 15+ enemy types with varying difficulty

## 7. Testing Strategy

### Unit Tests
- Combat damage calculations
- Character leveling and stat growth
- Quest objective validation
- Inventory management and weight limits
- State serialization/deserialization

### Integration Tests
- Full combat encounters
- Quest completion workflows
- Save/load game state
- NPC dialogue interactions

### Target Coverage: >80%

## 8. Performance Constraints

- Game loop: 60 FPS (text rendering)
- Save/load time: <2 seconds
- Memory footprint: <100MB
- Support for 50+ enemies on screen without lag

## 9. UI/UX Specifications

### Main Screens
1. **Title Menu**: New Game, Load Game, Settings, Quit
2. **Exploration View**: Character info, world map/area, current location
3. **Combat View**: Enemy portrait, health bars, action menu, combat log
4. **Inventory**: Items, equipment, stats, comparison tooltips
5. **Dialogue**: NPC name, dialogue text, response options
6. **Quest Log**: Active quests, completed quests, objectives

### Color & Formatting
- Health bars: RED for low, GREEN for full
- Quest active: YELLOW, completed: GREEN, failed: RED
- Damage numbers: RED, Healing: GREEN, Special effects: CYAN

## 10. Deployment & Distribution

### Platform Support
- Windows, macOS, Linux (terminal-based)
- Python 3.9+ required

### Distribution Method
- GitHub repository with README
- pip-installable package (optional)
- Standalone executable (PyInstaller, optional)

## 11. Future Enhancements (Out of Scope)
- Multiplayer/networking
- Advanced graphics (Pygame/Pyglet visuals)
- Complex procedural generation
- Real-time combat
- Mobile support
