# FW Quest System

Modular quest framework with DataAsset-driven definitions, instanced tasks/conditions/rewards, party support, and compact replication for Unreal Engine 5.

## Status: Near Ready

## Overview

FWQuestSystem is a production-ready quest management framework. It provides DataAsset-driven quest definitions with instanced tasks, conditions, and rewards. Features include event-driven task progress, party quest sharing, time-limited quests with bonus rewards, daily/weekly resets, compact network replication (~16 bytes per quest), JSON serialization for persistence, and full Blueprint extensibility for custom behaviors.

## Dependencies

| Module | Required |
|--------|----------|
| GameplayTags | Yes |
| GameplayAbilities | Yes |
| GameplayTasks | Yes |
| Json / JsonUtilities | Yes |
| NetCore | Yes |
| FWPartySystem | Optional (compile-time) |

## Installation

1. Copy the `FWQuestSystem` folder into your project's `Plugins/` directory
2. Enable the plugin and GameplayAbilities in your `.uproject` file
3. Add `"FWQuestSystem"` to your module's `Build.cs` dependencies

## Quick Start

```cpp
// Add component to PlayerController or PlayerState
UFWQuestManagerComponent* QuestMgr = CreateDefaultSubobject<UFWQuestManagerComponent>(TEXT("QuestManager"));
QuestMgr->SetQuestDatabase(MyQuestDatabaseAsset);

// Accept a quest
QuestMgr->AcceptQuest(TEXT("quest_slay_wolves"));

// Report events from game systems
QuestMgr->OnEnemyKilled(TEXT("wolf"), 1);
QuestMgr->OnItemCollected(TEXT("wolf_pelt"), 3);
QuestMgr->OnLocationReached(TEXT("hunters_lodge"));

// Turn in completed quest
QuestMgr->TurnInQuest(TEXT("quest_slay_wolves"));

// Listen for events
QuestMgr->OnQuestAccepted.AddDynamic(this, &AMyController::OnQuestAccepted);
QuestMgr->OnTaskProgressUpdated.AddDynamic(this, &AMyController::OnTaskProgress);
QuestMgr->OnQuestCompleted.AddDynamic(this, &AMyController::OnQuestCompleted);
```

## Component

### UFWQuestManagerComponent

Core component for quest management. Attach to PlayerController or PlayerState. Fully replicated with compact serialization.

#### Quest Actions

| Function | Description |
|----------|-------------|
| `AcceptQuest(QuestId)` | Accept an available quest |
| `AbandonQuest(QuestId)` | Abandon an active quest |
| `TurnInQuest(QuestId)` | Turn in a completed quest (grants rewards) |
| `FailQuest(QuestId)` | Fail an active quest |

#### Event-Based Progress

| Function | Description |
|----------|-------------|
| `ProcessQuestEvent(Event)` | Process a generic quest event |
| `OnEnemyKilled(EnemyId, Count, Tags)` | Report enemy kill |
| `OnLocationReached(LocationId, ZoneId)` | Report location reached |
| `OnNPCInteracted(NPCId)` | Report NPC interaction |
| `OnItemCollected(ItemId, Count)` | Report item collected |
| `OnItemCrafted(ItemId, Count)` | Report item crafted |
| `OnItemUsed(ItemId, Count)` | Report item used |
| `OnObjectInteracted(ObjectId)` | Report world object interaction |
| `OnCustomObjective(ObjectiveId, Count)` | Report custom objective |

#### Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `GetAvailableQuests()` | `TArray<UFWQuestDefinition*>` | Quests with met prerequisites |
| `GetActiveQuests()` | `TArray<FFWQuestInstance>` | Currently active quests |
| `GetCompletableQuests()` | `TArray<FFWQuestInstance>` | Quests ready to turn in |
| `GetActiveQuest(QuestId)` | `FFWQuestInstance` | Specific active quest |
| `IsQuestActive(QuestId)` | `bool` | Check if quest is active |
| `ArePrerequisitesMet(QuestId)` | `bool` | Check prerequisites |
| `GetTaskProgress(QuestId, TaskId)` | `int32, int32` | Current and required progress |
| `HasQuestExpired(QuestId)` | `bool` | Check time expiration |
| `GetQuestTimeRemaining(QuestId)` | `FTimespan` | Time remaining |
| `GetActiveQuestCount()` | `int32` | Number of active quests |

#### Party Integration

| Function | Description |
|----------|-------------|
| `ShareQuestWithParty(QuestId)` | Share quest with party members |
| `SetPartyManager(Component)` | Set party manager reference |
| `IsPartySharingAvailable()` | Check if FWPartySystem is available (static) |

#### Save/Load

| Function | Description |
|----------|-------------|
| `GetSaveData()` | Get serializable save data |
| `LoadSaveData(SaveData)` | Load from save data |
| `SerializeToJson()` | Serialize to JSON string |
| `DeserializeFromJson(Json)` | Load from JSON string |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnQuestAccepted` | `QuestId, QuestDef` | Quest accepted |
| `OnQuestCompleted` | `QuestId, bTimeBonusAchieved` | Quest completed |
| `OnQuestAbandoned` | `QuestId` | Quest abandoned |
| `OnQuestFailed` | `QuestId` | Quest failed |
| `OnTaskProgressUpdated` | `QuestId, TaskId, Progress, Required` | Task progress changed |
| `OnTaskCompleted` | `QuestId, TaskId` | Task completed |
| `OnTaskActivated` | `QuestId, TaskId` | Task became active |
| `OnQuestShared` | `QuestId, SharedByName` | Quest shared by party member |
| `OnRewardsGranted` | `RewardIds` | Rewards granted |
| `OnQuestTimeExpired` | `QuestId` | Timed quest expired |

## Subsystem

### UFWQuestStateSubsystem

GameInstance subsystem for global quest state that persists across level transitions.

| Function | Description |
|----------|-------------|
| `FindQuest(QuestId)` | Look up quest definition |
| `RecordQuestCompletion(QuestId, bTimeBonus)` | Record completion |
| `IsQuestEverCompleted(QuestId)` | Check completion history |
| `GetQuestCompletionCount(QuestId)` | Times completed |
| `IsQuestOffCooldown(QuestId)` | Check repeat cooldown |
| `GetQuestCooldownRemaining(QuestId)` | Time until repeatable |
| `CheckDailyReset()` / `CheckWeeklyReset()` | Check and process resets |
| `GetTimeUntilDailyReset()` / `GetTimeUntilWeeklyReset()` | Time until next reset |

## Data Assets

### UFWQuestDatabase

Central registry of all quest definitions with indexed lookup.

| Function | Description |
|----------|-------------|
| `FindQuestById(QuestId)` | Look up by ID |
| `GetQuestByIndex(Index)` | Look up by index (for replication) |
| `GetQuestsByCategory(Category)` | Filter by category |
| `GetQuestsByTags(Tags)` | Filter by gameplay tags |
| `GetQuestsByGiver(QuestGiverId)` | Filter by quest giver |
| `GetQuestsByZone(ZoneName)` | Filter by zone |

### UFWQuestDefinition

Primary configuration for a single quest.

| Section | Key Properties |
|---------|---------------|
| **Identity** | `QuestId`, `QuestName`, `Description`, `LoreText` |
| **Classification** | `Category`, `QuestTags`, `RecommendedLevel`, `QuestGiver`, `ZoneName` |
| **Display** | `DisplaySettings` (icon, banner, tint, priority, map markers) |
| **Tasks** | `Tasks[]` (instanced), `bSequentialTasks`, `bAutoComplete` |
| **Prerequisites** | `Prerequisites[]` (instanced conditions) |
| **Rewards** | `Rewards[]`, `TimeBonusRewards[]` (instanced) |
| **Time** | `TimeSettings` (limit, bonus threshold, fail on expire, pause on logout) |
| **Repeat** | `RepeatType`, `RepeatCooldownSeconds`, `MaxRepeatCount` |
| **Party** | `PartySettings` (shareable, sync mode, party-wide rewards) |
| **Chain** | `NextQuest`, `bAutoOfferNext` |

### UFWQuestCategory

Detailed category organization with hierarchy, sort order, and behavior settings.

## Task System

All tasks extend `UFWQuestTaskBase` (abstract, Blueprintable, instanced inline). Tasks define what the player must do.

### Built-in Tasks

| Task | Trigger | Key Properties |
|------|---------|---------------|
| `UFWTask_Slay` | OnEnemyKilled | `TargetEnemyId`, `RequiredTargetTags`, `bRequireKillingBlow`, `bCountAssists` |
| `UFWTask_Collect` | OnItemCollected | `TargetItemId`, `RequiredItemTags`, `bConsumeOnTurnIn`, `bCountExistingItems` |
| `UFWTask_Travel` | OnLocationReached | `TargetLocationId`, `TargetZoneName`, `bUseProximity`, `bUnlocksFastTravel` |
| `UFWTask_TalkTo` | OnNPCInteracted | `TargetNPCId`, `bRequireDialogueCompletion`, `RequiredDialogueNode` |
| `UFWTask_Interact` | OnInteract | `TargetObjectId`, `InteractionType`, `bShowInteractionPrompt` |
| `UFWTask_Timer` | OnTimerComplete | `TimerMode` (Wait/Survive/Countdown), `DurationSeconds`, `bPauseInCombat` |
| `UFWTask_Custom` | OnCustom | `ObjectiveId`, `PayloadKey`, Blueprint events for custom logic |

### Task Base Properties

| Property | Type | Description |
|----------|------|-------------|
| `TaskId` | `FGuid` | Auto-generated unique ID |
| `DisplayName` | `FText` | UI display name |
| `RequiredAmount` | `int32` | Target progress count |
| `bIsOptional` | `bool` | Not required for completion |
| `bIsHidden` | `bool` | Hidden until prerequisites met |
| `PrerequisiteTaskIndices` | `TArray<int32>` | Tasks that must complete first |
| `TriggerType` | `EFWTaskTrigger` | Event type this responds to |
| `EventFilterTags` | `FGameplayTagContainer` | Additional event filtering |
| `WorldLocation` | `FVector` | Map marker position |

### Task Virtual Interface

| Function | Description |
|----------|-------------|
| `CanActivate(Context)` | Check if task can become active |
| `OnActivate(Context, Progress)` | Called when task starts |
| `HandleQuestEvent(Context, Event, Progress)` | Process an event |
| `OnComplete(Context, Progress)` | Called when task completes |
| `GetProgressText(Context, TaskIndex)` | UI progress text |
| `GetObjectiveText(Context, TaskIndex)` | UI objective text |

## Condition System

All conditions extend `UFWQuestConditionBase` (abstract, Blueprintable, instanced). Support `bInvert` for NOT logic and `EvaluationMode` (OnOffer, OnAccept, Continuous, OnTurnIn).

### Built-in Conditions

| Condition | Properties | Description |
|-----------|-----------|-------------|
| `UFWCondition_Level` | `RequiredLevel`, `MaxLevel` | Player level range |
| `UFWCondition_QuestComplete` | `RequiredQuestId`, `bRequireTimeBonus`, `MinCompletionCount` | Previous quest completion |
| `UFWCondition_HasItem` | `RequiredItemId`, `RequiredQuantity`, `bConsumeOnAccept` | Item ownership |
| `UFWCondition_Reputation` | `FactionId`, `Comparison`, `RequiredValue` | Faction reputation |
| `UFWCondition_Time` | `TimeType`, time/day/date settings | Time-based gating |
| `UFWCondition_And` | `Conditions[]`, `bShortCircuit` | All must be true |
| `UFWCondition_Or` | `Conditions[]`, `MinRequired` | At least N must be true |
| `UFWCondition_Custom` | `ConditionId`, `Parameters`, Blueprint events | Custom logic |

## Reward System

All rewards extend `UFWQuestRewardBase` (abstract, Blueprintable, instanced). Support `TimeBonusMultiplier` and `bIsBonusReward`.

### Built-in Rewards

| Reward | Properties | Description |
|--------|-----------|-------------|
| `UFWReward_Experience` | `ExperienceAmount`, `bScaleWithLevel` | Grant player XP |
| `UFWReward_Currency` | `CurrencyType`, `CurrencyAmount` | Grant currency |
| `UFWReward_Item` | `ItemId`, `Quantity`, `MinQuality`, `MaxQuality` | Grant items |
| `UFWReward_Reputation` | `FactionId`, `ReputationAmount` | Modify faction standing |
| `UFWReward_SkillXP` | `SkillTag`, `SkillXPAmount` | Grant skill XP |
| `UFWReward_Unlock` | `UnlockType`, `UnlockId` | Unlock content (cosmetic, ability, recipe, etc.) |
| `UFWReward_Custom` | `RewardId`, `CustomAmount`, `Parameters`, Blueprint events | Custom logic |

## Core Types

### Quest States

`Available` → `Active` → `ReadyToTurnIn` → `Completed` | `Failed` | `Abandoned`

### EFWQuestCategory

`MainStory`, `Side`, `Daily`, `Weekly`, `World`, `Dungeon`, `Guild`, `Event`, `Profession`, `Challenge`

### EFWQuestRepeatType

`None`, `Cooldown`, `Daily`, `Weekly`, `Unlimited`

### EFWTaskTrigger

`OnEnemyKilled`, `OnLocationReached`, `OnItemCollected`, `OnItemCrafted`, `OnItemUsed`, `OnNPCInteracted`, `OnInteract`, `OnTimerComplete`, `OnCustom`

### FFWQuestEvent

| Field | Type | Description |
|-------|------|-------------|
| `EventType` | `EFWTaskTrigger` | Event type |
| `EventTag` | `FGameplayTag` | Specific filtering tag |
| `TargetId` | `FName` | Target identifier (enemy, item, location, etc.) |
| `Amount` | `int32` | Quantity (default 1) |
| `Location` | `FVector` | World position |
| `ZoneId` | `FName` | Zone identifier |
| `Tags` | `FGameplayTagContainer` | Additional filtering tags |
| `Payload` | `TMap<FName, FString>` | Custom data (local only) |

### FFWQuestContext

Execution context passed to all tasks, conditions, and rewards:

`QuestDefinition`, `QuestInstance`, `PlayerPawn`, `PlayerController`, `PlayerState`, `QuestManager`, `StateSubsystem`, `Instigator`, `World`

## Architecture

```
Data Layer                    Runtime Layer               Network
──────────                    ─────────────               ───────
UFWQuestDatabase              UFWQuestManagerComponent    FFWQuestInstanceCompact
├── UFWQuestDefinition[]      ├── Accept/Abandon/TurnIn   (~16 bytes/quest)
│   ├── Tasks[] (instanced)   ├── ProcessQuestEvent()     FFWTaskProgressCompact
│   ├── Conditions[]          ├── Party Integration       (~4 bytes/task)
│   └── Rewards[]             └── Save/Load (JSON)
│                                                         Server RPCs
UFWQuestCategory[]            UFWQuestStateSubsystem      (Accept, Abandon,
                              ├── Completion History       TurnIn, ProcessEvent)
                              ├── Repeat Cooldowns
                              └── Daily/Weekly Resets

Event Flow:
Game System → ProcessQuestEvent(FFWQuestEvent)
  → For each active quest → For each task
    → Check TriggerType + EventFilterTags
    → Task.HandleQuestEvent() → Update progress
    → Check completion → Activate dependent tasks
    → All required complete? → ReadyToTurnIn
```

### Key Design Patterns

- **Instanced per-quest configuration** — Tasks, conditions, rewards are EditInlineNew instances
- **BlueprintNativeEvent** — C++ defaults with Blueprint override capability
- **Context pattern** — FFWQuestContext provides unified access to player/world/quest data
- **Event-driven progress** — Decoupled from specific game systems
- **Compact replication** — Full state stored locally, compact data sent over network
- **Composition** — And/Or conditions and Custom tasks support flexible logic
- **DataAsset-driven** — All quest content is designer-created, no code needed

## Source Files

| File | Description |
|------|-------------|
| `FWQuestTypes.h` | Enums, structs, delegates, events |
| `FWQuestDefinition.h/cpp` | Quest definition data asset |
| `FWQuestDatabase.h/cpp` | Quest database with indexed lookup |
| `FWQuestCategory.h` | Quest category data asset |
| `FWQuestManagerComponent.h/cpp` | Core quest management component |
| `FWQuestStateSubsystem.h/cpp` | Global state subsystem |
| `FWQuestTaskBase.h/cpp` | Abstract task base + 7 task implementations |
| `FWQuestConditionBase.h/cpp` | Abstract condition base + 8 condition implementations |
| `FWQuestRewardBase.h/cpp` | Abstract reward base + 7 reward implementations |
| `FWQuestSystemModule.h/cpp` | Module implementation |
