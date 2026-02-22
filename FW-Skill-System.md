# FW Skill System

RS-style skill progression with XP curves, leveling, combat XP integration, GAS attribute sync, milestone rewards, and skill-gated content for Unreal Engine 5.

## Overview

FWSkillSystem provides a complete skill progression solution with:

- **15 skills** across 3 categories (Combat, Gathering, Artisan)
- **RS-style XP curve** with exponential scaling adapted to configurable level caps
- **Per-skill custom curves** via DataAssets with `FRuntimeFloatCurve`
- **GAS attribute binding** -- skill levels and XP sync to GameplayAbility attributes
- **Combat XP formula** -- damage-based XP with kill bonuses
- **Skill requirements** -- gate content by skill levels
- **Milestone rewards** -- grant custom rewards at key skill levels
- **Expansion support** -- level cap raises with XP compression for catch-up
- **Server-authoritative** -- all XP awards processed on server
- **100% Blueprint-exposed** -- all queries and events available in Blueprint

## Dependencies

- GameplayAbilities plugin (included with engine)

## Installation

### 1. Enable the Plugin

Add to your `.uproject`:

```json
{
  "Plugins": [
    { "Name": "FWSkillSystem", "Enabled": true }
  ]
}
```

### 2. Add Module Dependency

In your game module's `Build.cs`:

```csharp
PublicDependencyModuleNames.Add("FWSkillSystem");
```

---

## Skills

### EFWSkillType

15 skills across 3 categories:

| Category | Skills |
|----------|--------|
| **Combat** (4) | Warfare, Marksmanship, Magic, Bounty |
| **Gathering** (4) | Woodcutting, Mining, Fishing, Husbandry |
| **Artisan** (7) | Cooking, Woodworking, Crafting, Smithing, Alchemy, Construction, Artifice |

### Skill Type Library

```cpp
UFWSkillTypeLibrary::GetSkillCategory(EFWSkillType::Mining);       // Gathering
UFWSkillTypeLibrary::GetSkillDisplayName(EFWSkillType::Warfare);   // "Warfare"
UFWSkillTypeLibrary::IsCombatSkill(EFWSkillType::Magic);           // true
UFWSkillTypeLibrary::NUM_SKILLS;                                    // 15
```

---

## Quick Start

### 1. Add the Component

Add `UFWSkillProgressionComponent` to your PlayerState:

```cpp
// MyPlayerState.h
UPROPERTY(VisibleAnywhere)
TObjectPtr<UFWSkillProgressionComponent> SkillProgression;

// MyPlayerState.cpp
AMyPlayerState::AMyPlayerState()
{
    SkillProgression = CreateDefaultSubobject<UFWSkillProgressionComponent>(
        TEXT("SkillProgression"));
}
```

Or via Blueprints: Add Component > search "FW Skill Progression".

### 2. Award XP

```cpp
// Server-side only
UFWSkillProgressionComponent* Skills = UFWSkillProgressionComponent::Get(PlayerPawn);
if (Skills)
{
    Skills->AwardSkillXP(EFWSkillType::Mining, 50.0f);
}

// Combat XP (damage-based)
Skills->AwardCombatXP(EFWSkillType::Warfare, DamageDealt, bKilledEnemy, EnemyLevel);
```

### 3. Query Skills

```cpp
int32 Level = Skills->GetSkillLevel(EFWSkillType::Mining);
float Progress = Skills->GetSkillLevelProgress(EFWSkillType::Mining); // 0.0-1.0
int32 TotalLevel = Skills->GetTotalLevel(); // Sum of all 15 skills
```

### 4. Gate Content

```cpp
FFWSkillRequirement Req(EFWSkillType::Smithing, 30);
if (Skills->MeetsRequirement(Req)) { /* Player qualifies */ }

// Multiple requirements
TArray<FFWSkillRequirement> Reqs;
Reqs.Add(FFWSkillRequirement(EFWSkillType::Mining, 20));
Reqs.Add(FFWSkillRequirement(EFWSkillType::Smithing, 15));
if (Skills->MeetsAllRequirements(Reqs)) { /* All gates passed */ }
```

### 5. Listen for Events

```cpp
Skills->OnSkillXPGained.AddDynamic(this, &AMyHUD::HandleXPGained);
Skills->OnSkillLevelUp.AddDynamic(this, &AMyHUD::HandleLevelUp);

void AMyHUD::HandleLevelUp(EFWSkillType Skill, int32 OldLevel, int32 NewLevel)
{
    // Show level-up celebration
}
```

---

## Skill Progression Component

### UFWSkillProgressionComponent

Server-authoritative component that lives on PlayerState. Tracks XP and levels for all 15 skills.

**Static Accessor:**

```cpp
// Resolves Pawn -> Controller -> PlayerState -> Component
UFWSkillProgressionComponent* Skills = UFWSkillProgressionComponent::Get(SomeActor);
```

**XP API (server only):**

| Method | Description |
|--------|-------------|
| `AwardSkillXP(Skill, XPAmount)` | Award XP to a specific skill |
| `AwardCombatXP(Skill, DamageDealt, bKill, EnemyLevel)` | Award combat XP with formula |

**Query API:**

| Method | Description |
|--------|-------------|
| `GetSkillLevel(Skill)` | Current level (1-MaxSkillLevel) |
| `GetSkillTotalXP(Skill)` | Total accumulated XP |
| `GetSkillLevelProgress(Skill)` | 0.0-1.0 progress within current level |
| `GetXPToNextLevel(Skill)` | XP remaining for next level |
| `GetMaxSkillLevel()` | Configured max level |
| `GetTotalLevel()` | Sum of all 15 skill levels |
| `GetSkillData(Skill)` | Full `FFWSkillData` struct |

**Requirements:**

| Method | Description |
|--------|-------------|
| `MeetsRequirement(Requirement)` | Check a single skill requirement |
| `MeetsAllRequirements(Requirements)` | Check multiple requirements (AND) |

**GAS Integration:**

| Method | Description |
|--------|-------------|
| `RegisterSkillAttributes(Skill, LevelAttr, XPAttr)` | Map skill to GAS attribute handles |
| `HasRegisteredAttribute(Skill)` | Check if GAS attributes are registered |
| `GetSkillDefinition(Skill)` | Get the DataAsset definition for a skill |

**Events:**

| Event | Signature | Description |
|-------|-----------|-------------|
| `OnSkillXPGained` | `(FFWSkillXPEvent)` | Any skill gained XP |
| `OnSkillLevelUp` | `(Skill, OldLevel, NewLevel)` | Any skill leveled up |

---

## XP Curve

### UFWSkillXPCurve

Static functions implementing a RuneScape-style exponential XP formula, scaled to the configurable level cap.

**Base formula (RS):**
```
Delta(L) = Floor((L + 300 * 2^(L/7)) / 4)
```

Adapted with:
- **Level scaling**: RS 1-99 range mapped to 1-MaxSkillLevel
- **GrindFactor**: Multiplier on XP requirements (1.0 = RS baseline)
- **Compression**: Reduced XP for levels <= PreviousMaxLevel (catch-up)

**Global Functions:**

| Method | Description |
|--------|-------------|
| `GetTotalXPForLevel(Level)` | Cumulative XP to reach a level (Level 1 = 0) |
| `GetXPDeltaForLevel(Level)` | XP needed for one level (from Level-1 to Level) |
| `GetLevelForTotalXP(TotalXP)` | Level achieved for given total XP (binary search) |
| `GetLevelProgress(TotalXP, CurrentLevel)` | 0.0-1.0 progress within level |

**Per-Skill Overloads** (use custom curve from `UFWSkillDefinition` if available):

| Method | Description |
|--------|-------------|
| `GetTotalXPForLevelWithSkill(Level, SkillDef)` | Uses custom curve or falls back to global |
| `GetLevelForTotalXPWithSkill(TotalXP, SkillDef)` | Uses custom curve or falls back to global |
| `GetXPDeltaForLevelWithSkill(Level, SkillDef)` | Uses custom curve or falls back to global |
| `GetLevelProgressWithSkill(TotalXP, Level, SkillDef)` | Uses custom curve or falls back to global |

---

## Data Assets

### UFWSkillDefinition

Per-skill DataAsset defining progression curve, metadata, and GAS attribute bindings.

**Create:** Content Browser > Right-click > Miscellaneous > Data Asset > FWSkillDefinition

| Property | Description |
|----------|-------------|
| `SkillType` | Which of the 15 skills this defines |
| `DisplayName` | Localized display name |
| `Description` | Localized description |
| `Category` | Combat, Gathering, or Artisan |
| `Icon` | Skill icon texture (soft reference) |
| `XPCurve` | Custom `FRuntimeFloatCurve` (X=Level, Y=Total XP). Leave empty for RS formula |
| `GrindFactorOverride` | Per-skill grind multiplier (0 = use global) |
| `LevelAttribute` | Optional GAS attribute for level sync |
| `XPAttribute` | Optional GAS attribute for XP sync |

| Method | Description |
|--------|-------------|
| `HasCustomXPCurve()` | True if custom curve has keys |
| `GetTotalXPForLevel(Level)` | XP required using custom curve |
| `GetLevelForTotalXP(TotalXP)` | Level lookup using custom curve |
| `HasAttributeBindings()` | True if both GAS attributes are set |

### UFWSkillDatabase

Central registry DataAsset containing all skill definitions. Assign in **Project Settings > Game > FW Skill System > SkillDatabase**.

**Create:** Content Browser > Right-click > Miscellaneous > Data Asset > FWSkillDatabase

| Method | Description |
|--------|-------------|
| `FindSkillDefinition(SkillType)` | Lookup a specific skill definition |
| `GetSkillsByCategory(Category)` | Get all definitions in a category |

Editor validation catches duplicate skill types and null entries.

---

## Milestone System

### UFWSkillMilestoneDefinition

DataAsset holding all skill milestones. Assign in **Project Settings > Game > FW Skill System > MilestoneDefinition**.

Each milestone (`FFWSkillMilestone`) specifies:
- `SkillType` -- which skill triggers the milestone
- `RequiredLevel` -- the level threshold (1-99)
- `Rewards` -- array of instanced UObjects implementing `IFWSkillMilestoneReward`
- `NotificationMessage` -- optional message shown to the player

| Method | Description |
|--------|-------------|
| `GetMilestonesForSkill(SkillType)` | All milestones for a skill, sorted by level |
| `GetMilestone(SkillType, Level, OutMilestone)` | Find a specific milestone |

### UFWSkillMilestoneComponent

Place on PlayerState alongside `UFWSkillProgressionComponent`. Listens to `OnSkillLevelUp` and grants milestone rewards automatically.

| Method | Description |
|--------|-------------|
| `CheckRetroactiveMilestones()` | Grant any missed milestones (e.g., on login) |
| `HasReceivedMilestone(Skill, Level)` | Check if already granted |
| `GetGrantedMilestoneKeys()` | Export for save/load |
| `SetGrantedMilestoneKeys(Keys)` | Restore from save data |

**Event:** `OnMilestoneReached(Skill, Level)` -- fires when any milestone is reached.

### IFWSkillMilestoneReward

Interface for custom milestone rewards. Implement on UObject subclasses:

```cpp
UCLASS(Blueprintable, EditInlineNew)
class UMyItemReward : public UObject, public IFWSkillMilestoneReward
{
    GENERATED_BODY()

public:
    UPROPERTY(EditAnywhere)
    TSubclassOf<AItem> ItemClass;

    UPROPERTY(EditAnywhere)
    int32 Quantity = 1;

    virtual void GrantReward_Implementation(const FFWSkillMilestoneContext& Context) override
    {
        // Grant item to player via Context.OwningActor
    }

    virtual FText GetRewardDisplayName_Implementation() const override
    {
        return FText::FromString(FString::Printf(TEXT("%dx %s"), Quantity, *ItemClass->GetName()));
    }

    virtual bool CanGrantReward_Implementation(const FFWSkillMilestoneContext& Context) const override
    {
        return Context.OwningActor.IsValid();
    }
};
```

---

## Skill Requirements

### FFWSkillRequirement

Gate content (items, recipes, areas, quests) by skill levels:

```cpp
struct FFWSkillRequirement
{
    EFWSkillType SkillType;
    int32 RequiredLevel;  // 1-99
};
```

Use `TArray<FFWSkillRequirement>` for multi-skill gates:

```cpp
TArray<FFWSkillRequirement> Reqs = {
    { EFWSkillType::Mining, 30 },
    { EFWSkillType::Smithing, 45 }
};

if (SkillProgression->MeetsAllRequirements(Reqs))
{
    // Can use adamantite anvil
}
```

---

## Core Types

### FFWSkillData

```cpp
struct FFWSkillData
{
    int32 Level = 1;
    float TotalXP = 0.0f;
    float XPToNextLevel = 0.0f;
};
```

### FFWSkillXPEvent

```cpp
struct FFWSkillXPEvent
{
    EFWSkillType SkillType;
    float XPAmount;
    float NewTotalXP;
    int32 NewLevel;
    bool bLeveledUp;
};
```

### FFWSkillMilestoneContext

```cpp
struct FFWSkillMilestoneContext
{
    EFWSkillType SkillType;
    int32 LevelReached;
    TWeakObjectPtr<AActor> OwningActor;
    TWeakObjectPtr<UFWSkillProgressionComponent> SkillComponent;
};
```

---

## Configuration

### Project Settings

Navigate to **Project Settings > Game > FW Skill System**:

| Setting | Default | Description |
|---------|---------|-------------|
| `SkillDatabase` | None | DataAsset containing per-skill definitions |
| `MaxSkillLevel` | 50 | Maximum level (1-99). Raise per expansion |
| `GrindFactor` | 1.0 | XP curve multiplier. Higher = more grind |
| `CompressionFactor` | 1.0 | XP reduction for old-cap levels (< 1.0 = catch-up) |
| `PreviousMaxLevel` | 0 | Old cap. Levels 1..this get compressed XP. 0 = off |
| `XPPerDamage` | 4.0 | Base combat XP per damage point |
| `KillBonusMultiplier` | 10.0 | Kill bonus = EnemyLevel * this |
| `MilestoneDefinition` | None | DataAsset containing milestone rewards |

### DefaultGame.ini

```ini
[/Script/FWSkillSystem.FWSkillSystemSettings]
MaxSkillLevel=50
GrindFactor=1.0
CompressionFactor=1.0
PreviousMaxLevel=0
XPPerDamage=4.0
KillBonusMultiplier=10.0
```

### Expansion Example

Launch with MaxSkillLevel=50. First expansion raises cap to 60:

```ini
MaxSkillLevel=60
PreviousMaxLevel=50
CompressionFactor=0.7  ; Levels 1-50 now require 70% of original XP
```

---

## GAS Integration

Skills optionally sync to Gameplay Attributes for replication and ability gating:

1. Create a `UAttributeSet` with level/XP attributes per skill
2. In `UFWSkillDefinition` DataAssets, assign `LevelAttribute` and `XPAttribute`
3. The progression component auto-registers bindings from the database on BeginPlay
4. Values pushed via `SetNumericAttributeBase()`

Manual registration:

```cpp
SkillProgression->RegisterSkillAttributes(
    EFWSkillType::Mining,
    MyAttrs->GetMiningLevelAttribute(),
    MyAttrs->GetMiningXPAttribute());
```

---

## Usage Examples

### Combat XP

```cpp
void AMyEnemy::OnDamaged(float Damage, AActor* DamageCauser)
{
    if (auto* Skills = UFWSkillProgressionComponent::Get(DamageCauser))
    {
        Skills->AwardCombatXP(EFWSkillType::Warfare, Damage, false, GetLevel());
    }
}

void AMyEnemy::OnKilled(AActor* Killer)
{
    if (auto* Skills = UFWSkillProgressionComponent::Get(Killer))
    {
        Skills->AwardCombatXP(EFWSkillType::Warfare, 0.0f, true, GetLevel());
    }
}
```

### Skill UI Widget

```cpp
void USkillWidget::RefreshSkill(EFWSkillType Skill)
{
    auto* Skills = UFWSkillProgressionComponent::Get(OwningPlayer);
    LevelText->SetText(FText::AsNumber(Skills->GetSkillLevel(Skill)));
    ProgressBar->SetPercent(Skills->GetSkillLevelProgress(Skill));
    XPText->SetText(FText::Format(INVTEXT("{0} XP to next"),
        FText::AsNumber(Skills->GetXPToNextLevel(Skill))));
}
```

---

## Architecture

```
UFWSkillSystemSettings (Project Settings)
    |
    +-- UFWSkillDatabase (DataAsset)
    |       +-- UFWSkillDefinition[] (per-skill DataAssets)
    |
    +-- UFWSkillMilestoneDefinition (DataAsset)
            +-- FFWSkillMilestone[] (with IFWSkillMilestoneReward rewards)

PlayerState
    +-- UFWSkillProgressionComponent (XP/levels for all 15 skills)
    |       +-- Syncs to UAbilitySystemComponent (optional)
    |       +-- Fires OnSkillXPGained, OnSkillLevelUp
    |
    +-- UFWSkillMilestoneComponent (optional)
            +-- Grants milestone rewards
            +-- Fires OnMilestoneReached
```

---

## Automated Tests

Run from the UE5 Session Frontend > Automation tab or via command line:

```
-ExecCmds="Automation RunTests FWSkillSystem"
```

20+ tests covering: skill classification, XP curve properties (monotonicity, boundaries, round-trips), level progress, requirements, struct defaults, settings validation, DataAsset behavior, milestone filtering, and edge cases.
