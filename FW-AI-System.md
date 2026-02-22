# FW AI System

MMO-style NPC behavior framework with threat tables, leash mechanics, spawning, and instance scaling for Unreal Engine 5.

## Status: Near Ready

## Overview

FWAISystem provides a production-ready AI framework for MMO-style NPC behavior. It implements WoW/FFXIV-style threat tables, soft/hard leash mechanics, dynamic spawning (point-based and volume-based), instance difficulty scaling, and a full suite of behavior tree nodes. Optionally integrates with FWFactionSystem for faction-based hostility and FWGASSystem for ability-driven combat.

## Dependencies

| Module | Required |
|--------|----------|
| AIModule | Yes |
| GameplayTags | Yes |
| GameplayAbilities | Yes |
| GameplayTasks | Yes |
| NavigationSystem | Yes |
| FWFactionSystem | Optional |
| FWGASSystem | Optional |

## Installation

1. Copy the `FWAISystem` folder into your project's `Plugins/` directory
2. Enable the plugin in your `.uproject` file
3. Add `"FWAISystem"` to your module's `Build.cs` dependencies

## Quick Start

```cpp
// 1. Place a spawn point in your level
// Select AFWNpcSpawnPoint and assign an NPC Definition data asset

// 2. Add components to your NPC pawn
UFWThreatComponent* ThreatComp = CreateDefaultSubobject<UFWThreatComponent>(TEXT("Threat"));
UFWLeashComponent* LeashComp = CreateDefaultSubobject<UFWLeashComponent>(TEXT("Leash"));

// 3. Listen for events
ThreatComp->OnNewHighestThreat.AddDynamic(this, &AMyNPC::OnTargetChanged);
LeashComp->OnLeashTriggered.AddDynamic(this, &AMyNPC::OnLeashTriggered);

// 4. Add threat from damage
ThreatComp->AddThreat(DamageInstigator, DamageAmount, EFWThreatReason::Damage);
```

## Components

### UFWThreatComponent

Per-NPC threat table (WoW/FFXIV style). Server-authoritative, sorted by descending threat value.

#### Functions

| Function | Description |
|----------|-------------|
| `AddThreat(Source, Amount, Reason)` | Add threat from an actor |
| `RemoveThreat(Source)` | Remove an actor from the threat table |
| `ClearAllThreat()` | Clear the entire threat table |
| `ModifyThreat(Source, Multiplier)` | Multiply threat for reduction abilities |
| `TransferThreat(From, To, Percentage)` | Transfer threat between actors (taunt mechanic) |
| `GetHighestThreat()` | Get the top threat target |
| `HasThreat()` | Check if threat table is non-empty |
| `GetThreatList()` | Get the full sorted threat table |
| `GetThreatValue(Source)` | Get a specific actor's threat value |

#### Properties

| Property | Default | Description |
|----------|---------|-------------|
| `ThreatDecayRate` | 2.0 | Threat/sec decay when not attacking |
| `TauntThreatMultiplier` | 1.5 | Taunt = 1.5x current top threat |
| `HealingThreatMultiplier` | 0.5 | Healing generates 0.5x damage threat |
| `ProximityThreatRadius` | 0 | Range for passive proximity threat (0 = disabled) |
| `MaxThreatEntries` | 40 | Maximum threat table size |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnThreatChanged` | `FFWThreatEvent` | Threat value changed |
| `OnThreatTableEmpty` | *(none)* | Last threat removed |
| `OnNewHighestThreat` | `AActor*` | Top threat target changed |

---

### UFWLeashComponent

Soft/hard leash mechanics. NPCs slow down in the soft zone, fully disengage at the hard radius, and regenerate HP while returning to spawn.

#### Functions

| Function | Description |
|----------|-------------|
| `SetSpawnAnchor(Location, Rotation)` | Override the spawn anchor point |
| `GetSpawnLocation()` | Get the anchor location |
| `GetDistanceFromSpawn()` | Current distance from anchor |
| `IsInSoftLeash()` | Between soft and hard radius |
| `IsLeashTriggered()` | Hard radius exceeded |
| `ShouldReset()` | Leashed + no threat for ResetDelay |
| `GetPursuitSpeedModifier()` | 1.0 normal, reduced in soft, 0.0 at hard |
| `CanLeash()` | Whether leashing is enabled (false for bosses) |
| `ResetToSpawn()` | Clear threat and restore HP |
| `BeginLeashing()` | Mark leash start time |

#### Properties

| Property | Default | Description |
|----------|---------|-------------|
| `LeashRadius` | 4000 | Hard leash distance (cm) |
| `SoftLeashRadius` | 3000 | Slow-down zone start (cm) |
| `RegenRatePercent` | 0.05 | HP regen as % of max per second |
| `PursuitSpeedMultiplier` | 0.6 | Movement speed in soft zone |
| `ResetDelay` | 8.0 | Seconds without threat before reset |
| `bResetHealthOnReturn` | true | Full heal on reaching spawn |
| `bCanLeash` | true | Enable leashing (false for bosses) |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnLeashTriggered` | `NPC, Distance` | Hard leash exceeded |
| `OnResetBegin` | *(none)* | Reset started |
| `OnResetComplete` | *(none)* | Reset finished, HP restored |

## Behavior Tree Nodes

### Tasks

| Task | Description |
|------|-------------|
| `UFWBTTask_FindThreatTarget` | Query threat component, set TargetActor BB key to highest-threat actor |
| `UFWBTTask_MoveToTarget` | Move toward target, abort if leash triggered |
| `UFWBTTask_ReturnToSpawn` | Move to spawn location, call ResetToSpawn() on arrival |
| `UFWBTTask_Patrol` | Dual-mode patrol: waypoint sequence or random roam with configurable wait times |
| `UFWBTTask_PlayAbility` | Activate a GAS ability by gameplay tag (requires FWGASSystem) |

### Services

| Service | Description |
|---------|-------------|
| `UFWBTService_UpdateThreat` | Continuous threat updates via AI Perception — adds proximity threat, decays old values, updates BB keys |
| `UFWBTService_CheckLeash` | Monitor leash state, update NpcState BB key to Leashing/Resetting/Combat |

### Decorators

| Decorator | Description |
|-----------|-------------|
| `UFWBTDecorator_HasThreat` | Gate combat subtree — true if threat table non-empty |
| `UFWBTDecorator_IsLeashing` | Gate combat — true when leash triggered (configurable: soft or hard only) |
| `UFWBTDecorator_FactionAttitude` | Check faction relationship between NPC and target (uses FWFactionSystem or IGenericTeamAgentInterface fallback) |

### Blackboard Keys

```cpp
namespace FWAIBBKeys {
    TargetActor    // AActor* — current threat target
    SpawnLocation  // FVector — NPC spawn anchor
    NpcState       // EFWNpcState — behavior state
    PatrolIndex    // int32 — waypoint index
    HasThreat      // bool — threat table non-empty
    HomeLocation   // FVector — home position
}
```

## Data Assets

### UFWNpcDefinition

Central data-driven configuration for an NPC archetype.

| Section | Properties |
|---------|-----------|
| **Identity** | `NpcId`, `DisplayName`, `Category` (Trash/Elite/Rare/Boss/WorldBoss), `NpcClass` |
| **AI Behavior** | `BehaviorTree`, `PatrolMode`, `RoamRadius`, `AggroRadius` |
| **Leash** | `LeashRadius`, `SoftLeashRadius`, `bCanLeash` |
| **Threat** | `ThreatDecayRate`, `TauntThreatMultiplier` |
| **Combat** | `BaseLevel`, `AbilityTags`, `AttributeDefaults` (DataTable) |
| **Scaling** | `TierScaling` (per-difficulty overrides) |
| **Faction** | `DefaultFactionId` |
| **Spawning** | `RespawnTime`, `MaxActiveInstances` |

### UFWSpawnTable

Weighted list of NPC definitions for zone-based spawning.

| Function | Description |
|----------|-------------|
| `Roll()` | Weighted random pick |
| `GetEntry(Index)` | Deterministic pick by index |

## Spawning System

### AFWNpcSpawnPoint

Level-placed actor for specific NPC placement with respawn timer management.

| Property | Default | Description |
|----------|---------|-------------|
| `NpcDefinition` | - | What NPC to spawn |
| `RespawnTime` | 0 | Override (0 = use definition value) |
| `InitialSpawnDelay` | 0 | Delay before first spawn |
| `MaxInstances` | 1 | Max concurrent NPCs |
| `PatrolPoints` | - | Local-space waypoints |
| `bSpawnOnBeginPlay` | true | Auto-spawn on level start |

| Function | Description |
|----------|-------------|
| `SpawnNpc()` | Spawn from definition, configure leash/threat |
| `StartRespawnTimer()` | Begin respawn countdown |
| `GetActiveCount()` | Count living NPCs |

### AFWNpcSpawnVolume

Zone-based density spawner using a box volume. Spawns/despawns based on player proximity.

| Property | Default | Description |
|----------|---------|-------------|
| `SpawnTable` | - | Weighted NPC list |
| `MaxNpcs` | 10 | Maximum density |
| `SpawnInterval` | 5.0 | Seconds between spawn checks |
| `DespawnDistance` | 15000 | Despawn if no player within (cm) |
| `SpawnDistance` | 10000 | Only spawn if player within (cm) |
| `bCheckNavmesh` | true | Validate spawn points on navmesh |

## Instance Scaling

### UFWInstanceScalingLibrary

Static functions for difficulty and party-size scaling.

| Function | Description |
|----------|-------------|
| `GetTierMultipliers(Tier)` | Default multipliers for difficulty tier |
| `ComputePartyScaling(PlayerCount, BaseConfig)` | Apply per-player additive scaling |
| `ApplyScalingToNpc(NpcActor, Config)` | Modify NPC GAS attributes (HP, damage) |
| `GetEffectiveHpMultiplier(Tier, PlayerCount)` | Combined tier + party HP multiplier |
| `GetEffectiveDamageMultiplier(Tier, PlayerCount)` | Combined tier + party damage multiplier |

### Difficulty Tiers

| Tier | HP | Damage | XP |
|------|-----|--------|-----|
| Normal | 1.0x | 1.0x | 1.0x |
| Hard | 2.0x | 1.5x | 1.75x |
| Mythic | 4.0x | 2.5x | 3.0x |

## Core Types

### EFWNpcState

`Idle` → `Patrol` → `Combat` → `Leashing` → `Resetting` → `Dead`

### EFWThreatReason

`Damage`, `Healing`, `Taunt`, `Proximity`, `AoE`

### EFWNpcCategory

`Trash`, `Elite`, `Rare`, `Boss`, `WorldBoss`

### EFWPatrolMode

`None`, `Waypoint`, `RandomRoam`

### EFWDifficultyTier

`Normal`, `Hard`, `Mythic`

### FFWThreatEntry

| Field | Type | Description |
|-------|------|-------------|
| `Source` | `TWeakObjectPtr<AActor>` | Threat source |
| `ThreatValue` | `float` | Cumulative threat |
| `LastThreatTime` | `float` | World time of last event |

### FFWInstanceScalingConfig

| Field | Type | Description |
|-------|------|-------------|
| `DifficultyTier` | `EFWDifficultyTier` | Difficulty tier |
| `HpMultiplier` | `float` | HP scaling |
| `DamageMultiplier` | `float` | Damage scaling |
| `XpMultiplier` | `float` | XP reward scaling |
| `ExpectedPlayerCount` | `int32` | Baseline party size |
| `PerPlayerHpScale` | `float` | Extra HP per player above baseline |
| `PerPlayerDamageScale` | `float` | Extra damage per player above baseline |

## Architecture

```
Behavior Tree
├── Service: UpdateThreat (perception → threat table)
├── Service: CheckLeash (distance → NPC state)
├── Selector
│   ├── [HasThreat?] Combat
│   │   ├── [!IsLeashing?] Chase + Attack
│   │   │   ├── FindThreatTarget
│   │   │   ├── MoveToTarget
│   │   │   └── PlayAbility
│   │   └── ReturnToSpawn (leashed)
│   └── Patrol (idle behavior)

Data Flow:
AFWNpcSpawnPoint/Volume → SpawnNpc() → Configure Components
UFWThreatComponent ←── AI Perception (proximity threat)
UFWLeashComponent ←── Distance Check (soft/hard zones)
UFWInstanceScalingLibrary → GAS Attributes (HP, Damage)
```

## Source Files

| File | Description |
|------|-------------|
| `FWAITypes.h` | Enums, structs, delegates, BB key constants |
| `FWThreatComponent.h/cpp` | Threat table component |
| `FWLeashComponent.h/cpp` | Leash mechanics component |
| `FWBTTask_*.h/cpp` | Behavior tree tasks (5 tasks) |
| `FWBTService_*.h/cpp` | Behavior tree services (2 services) |
| `FWBTDecorator_*.h/cpp` | Behavior tree decorators (3 decorators) |
| `FWNpcDefinition.h/cpp` | NPC definition data asset |
| `FWSpawnTable.h/cpp` | Spawn table data asset |
| `FWNpcSpawnPoint.h/cpp` | Point-based spawner |
| `FWNpcSpawnVolume.h/cpp` | Volume-based density spawner |
| `FWInstanceScalingLibrary.h/cpp` | Difficulty scaling functions |
| `FWAISystemModule.h/cpp` | Module implementation |
