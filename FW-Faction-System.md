# FW Faction System

Dynamic faction and reputation system with five-level attitude resolution, AI team integration, personal reputation overrides, reputation propagation, network replication, and pluggable persistence for Unreal Engine 5.

## Overview

FWFactionSystem provides a complete faction and reputation solution with:

- **Five-level attitudes**: Allied, Friendly, Neutral, Unfriendly, Hostile
- **Global reputation matrix**: Faction-to-faction scores loaded from DataAssets
- **Personal reputation overrides**: Per-actor reputation that layers on top of global matrix
- **IGenericTeamAgentInterface bridge**: Automatic AI targeting integration
- **Configurable thresholds**: Per-faction score breakpoints for attitude tiers
- **Reputation propagation**: Changes to one faction cascade to allies with configurable falloff
- **Network replication**: Faction ID and personal reputations replicated
- **DataAsset-driven**: Factions defined as PrimaryDataAssets with AssetManager
- **Pluggable persistence**: Abstract handler class for save/load via any backend
- **Debug tools**: Console commands, debug HUD, reputation matrix dump
- **100% Blueprint-exposed**: All queries and events available in Blueprint

## Dependencies

- AIModule (included with engine)
- GameplayTags (included with engine)

## Installation

### 1. Enable the Plugin

Add to your `.uproject`:

```json
{
  "Plugins": [
    { "Name": "FWFactionSystem", "Enabled": true }
  ]
}
```

### 2. Add Module Dependency

In your game module's `Build.cs`:

```csharp
PublicDependencyModuleNames.Add("FWFactionSystem");
```

### 3. Register Faction Assets

In `DefaultGame.ini`:

```ini
[/Script/Engine.AssetManagerSettings]
+PrimaryAssetTypesToScan=(PrimaryAssetType="FactionDef",AssetBaseClass="/Script/FWFactionSystem.FWFactionDefinition",bHasBlueprintClasses=false,bIsEditorOnly=false,Directories=((Path="/Game/Data/Factions")))
```

---

## Quick Start

### 1. Create Factions

Content Browser > Right-click > Miscellaneous > Data Asset > FWFactionDefinition

Configure each faction with FactionId, DisplayName, TeamId, Color, and default relationships.

### 2. Add the Component

```cpp
UPROPERTY(VisibleAnywhere)
TObjectPtr<UFWFactionComponent> FactionComp;

AMyNPC::AMyNPC()
{
    FactionComp = CreateDefaultSubobject<UFWFactionComponent>(TEXT("FactionComp"));
}
```

For NPCs, set `DefaultFactionId` in the editor. For players, set at runtime via `SetFaction()`.

### 3. Check Attitudes

```cpp
UFWFactionSubsystem* FactionSys = GetWorld()->GetSubsystem<UFWFactionSubsystem>();
EFWFactionAttitude Attitude = FactionSys->GetAttitudeBetweenActors(ActorA, ActorB);

// Or use the Blueprint Library
bool bHostile = UFWFactionBlueprintLibrary::AreActorsHostile(ActorA, ActorB);
```

### 4. Modify Reputation

```cpp
// Global (affects all actors in these factions)
FactionSys->ModifyFactionReputation("Militia", "Bandits", -15.0f, /*bPropagate=*/true);

// Personal (per-actor override)
FactionComp->ModifyPersonalReputation("Merchants", 10.0f);
```

---

## Faction Subsystem

### UFWFactionSubsystem

World subsystem managing global faction state. Created automatically per world.

**Definition Access:**

| Method | Description |
|--------|-------------|
| `GetFactionDefinition(FactionId)` | Get definition by FactionId |
| `GetFactionByTeamId(TeamId)` | Get definition by TeamId |
| `GetAllFactions()` | Get all loaded definitions |

**Reputation Matrix:**

| Method | Description |
|--------|-------------|
| `GetFactionReputation(Source, Target)` | Get global reputation score |
| `GetFactionAttitude(Source, Target)` | Get 5-level attitude from reputation |
| `GetAttitudeBetweenActors(Source, Target)` | Resolve full attitude (personal + global) |
| `ModifyFactionReputation(Source, Target, Delta, bPropagate)` | Change global reputation (server) |
| `SetFactionReputation(Source, Target, Value)` | Set absolute reputation (server) |

**Component Registry:**

| Method | Description |
|--------|-------------|
| `GetComponentsInFaction(FactionId)` | Get all components in a faction |

**Persistence:**

| Method | Description |
|--------|-------------|
| `SavePlayerFactionData(PlayerId, Data)` | Save via persistence handler |
| `LoadPlayerFactionData(PlayerId)` | Load via persistence handler |
| `GetPersistenceHandler()` | Get the active handler instance |

**Events:**

| Event | Signature | Description |
|-------|-----------|-------------|
| `OnFactionWarDeclared` | `(FactionA, FactionB)` | Two factions crossed into Hostile |
| `OnFactionAllianceFormed` | `(FactionA, FactionB)` | Two factions crossed into Allied |
| `OnGlobalAttitudeChanged` | `(FFWAttitudeChangeEvent)` | Any global attitude change |
| `OnFactionDataLoaded` | `(Result, Data)` | Player data loaded |
| `OnFactionDataSaved` | `(Result)` | Player data saved |

---

## Faction Component

### UFWFactionComponent

Per-actor component for faction identity, personal reputation, and AI integration.

**Faction Identity:**

| Method | Description |
|--------|-------------|
| `GetCurrentFactionId()` | Current faction FName |
| `GetGenericTeamId()` | UE FGenericTeamId for AI |
| `SetFaction(NewFactionId)` | Change faction (server only) |

**Personal Reputation:**

| Method | Description |
|--------|-------------|
| `GetPersonalReputation(FactionId)` | Personal rep score (0 if none) |
| `ModifyPersonalReputation(FactionId, Delta)` | Modify personal rep (server only) |
| `SetPersonalReputation(FactionId, Value)` | Set absolute personal rep (server only) |

**Persistence:**

| Method | Description |
|--------|-------------|
| `GetFactionPlayerData()` | Export as serializable struct |
| `ApplyFactionPlayerData(Data)` | Apply loaded data (server only) |

**Server RPCs:**

| Method | Description |
|--------|-------------|
| `Server_SetFaction(NewFactionId)` | Client-to-server faction change request |
| `Server_ModifyPersonalReputation(FactionId, Delta)` | Client-to-server rep modification |

**Events:**

| Event | Signature | Description |
|-------|-----------|-------------|
| `OnFactionChanged` | `(OldFactionId, NewFactionId)` | Faction changed |
| `OnReputationChanged` | `(FactionId, OldScore, NewScore)` | Personal rep changed |
| `OnAttitudeChanged` | `(FFWAttitudeChangeEvent)` | Attitude change affects this actor |

**Replicated Properties:**

| Property | Replication |
|----------|-------------|
| `CurrentFactionId` | All clients |
| `PersonalReputations` | Owning client only |
| `DefaultFactionId` | Editor only (set for NPCs) |

---

## Faction Definitions

### UFWFactionDefinition

PrimaryDataAsset defining a faction. Registered with AssetManager as type `"FactionDef"`.

**Create:** Content Browser > Right-click > Miscellaneous > Data Asset > FWFactionDefinition

**Identity:**

| Property | Description |
|----------|-------------|
| `FactionId` | Unique FName identifier |
| `DisplayName` | Localized display name |
| `Description` | Lore text (multiline) |
| `Icon` | Faction icon texture (soft reference) |
| `FactionColor` | UI/debug color |
| `TeamId` | Maps to FGenericTeamId (0-254, must be unique). 255 = NoTeam |

**Classification:**

| Property | Description |
|----------|-------------|
| `FactionTags` | GameplayTagContainer for categorization |
| `bPlayerJoinable` | Whether players can join through gameplay |
| `bHidden` | Hidden from UI listings |

**Reputation:**

| Property | Description |
|----------|-------------|
| `ReputationThresholds` | Per-faction score breakpoints for attitude tiers |
| `DefaultRelationships` | Initial reputation toward other factions |
| `PropagationRules` | Rules for cascading rep changes to allies |

---

## Reputation System

### How Attitudes Are Resolved

1. **Personal reputation** is checked first (per-actor overrides)
2. If no personal rep exists, the **global reputation matrix** is used
3. The score is converted to a five-level attitude using the source faction's thresholds

### Reputation Thresholds

Default thresholds (configurable per faction):

| Threshold | Default | Result |
|-----------|---------|--------|
| AlliedThreshold | 75.0 | Score >= 75 = Allied |
| FriendlyThreshold | 25.0 | Score >= 25 = Friendly |
| UnfriendlyThreshold | -25.0 | Score >= -25 = Neutral |
| HostileThreshold | -75.0 | Score < -75 = Hostile |

### Reputation Propagation

When `ModifyFactionReputation` is called with `bPropagate = true`:
1. The direct reputation change is applied
2. For each `PropagationRule` on the source faction, the delta is multiplied by `FalloffMultiplier` and applied to the target faction

Example: Player gains +100 rep with Militia. Militia has a propagation rule to Knights with 0.5 falloff. Result: Knights also gain +50 rep with the player's faction.

---

## AI Integration

### IGenericTeamAgentInterface

The faction component bridges to UE's AI team system:

```cpp
// In your AI Controller
ETeamAttitude::Type AMyAIController::GetTeamAttitudeTowards(const AActor& Other) const
{
    return UFWFactionComponent::SolveTeamAttitude(GetPawn(), &Other);
}

FGenericTeamId AMyAIController::GetGenericTeamId() const
{
    if (auto* Comp = UFWFactionBlueprintLibrary::GetFactionComponent(
            const_cast<AMyAIController*>(this)))
    {
        return Comp->GetGenericTeamId();
    }
    return FGenericTeamId::NoTeam;
}
```

### Attitude Mapping

| Faction Attitude | UE Team Attitude |
|-----------------|-----------------|
| Allied | Friendly |
| Friendly | Friendly |
| Neutral | Neutral |
| Unfriendly | Hostile |
| Hostile | Hostile |

---

## Persistence

### UFWFactionPersistenceHandler

Abstract base class for save/load. Override in your project:

```cpp
UCLASS()
class UMyFactionPersistence : public UFWFactionPersistenceHandler
{
    GENERATED_BODY()

public:
    virtual void SavePlayerFactionData(
        const FString& PlayerId,
        const FFWFactionPlayerData& Data,
        FOnFactionSaveComplete OnComplete) override
    {
        // Save to your backend (REST API, SaveGame, cloud, etc.)
        OnComplete.ExecuteIfBound(EFWFactionOperationResult::Success);
    }

    virtual void LoadPlayerFactionData(
        const FString& PlayerId,
        FOnFactionLoadComplete OnComplete) override
    {
        // Load from your backend
        FFWFactionPlayerData Data;
        Data.PrimaryFactionId = LoadedFactionId;
        Data.PersonalReputations = LoadedReps;
        OnComplete.ExecuteIfBound(EFWFactionOperationResult::Success, Data);
    }
};
```

Set in **Project Settings > Game > Faction System > PersistenceHandlerClass**.

### Save/Load Player Data

```cpp
// Save
FFWFactionPlayerData SaveData = FactionComp->GetFactionPlayerData();
FactionSys->SavePlayerFactionData(PlayerId, SaveData);

// Load
FactionSys->OnFactionDataLoaded.AddDynamic(this, &AMyGM::OnDataLoaded);
FactionSys->LoadPlayerFactionData(PlayerId);

void AMyGM::OnDataLoaded(EFWFactionOperationResult Result, const FFWFactionPlayerData& Data)
{
    if (Result == EFWFactionOperationResult::Success)
    {
        FactionComp->ApplyFactionPlayerData(Data);
    }
}
```

---

## Blueprint Library

### UFWFactionBlueprintLibrary

| Method | Description |
|--------|-------------|
| `GetFactionComponent(Actor)` | Get component (checks actor, pawn, controller) |
| `AreActorsHostile(A, B)` | True if hostile/unfriendly attitude |
| `AreActorsFriendly(A, B)` | True if friendly/allied attitude |
| `AreActorsSameFaction(A, B)` | True if same faction |
| `GetAttitudeDisplayName(Attitude)` | Localized name ("Allied", "Hostile", etc.) |
| `GetAttitudeColor(Attitude)` | UI color (Green/Blue/Yellow/Orange/Red) |

---

## Core Types

### EFWFactionAttitude

```cpp
enum class EFWFactionAttitude : uint8
{
    Allied,       // >= 75 (default)
    Friendly,     // >= 25
    Neutral,      // >= -25
    Unfriendly,   // >= -75
    Hostile       // < -75
};
```

### EFWFactionOperationResult

```cpp
enum class EFWFactionOperationResult : uint8
{
    Success, NetworkError, Unauthorized, NotFound,
    AlreadyMember, NotMember, InvalidRequest, Failed
};
```

### FFWFactionPlayerData

```cpp
struct FFWFactionPlayerData
{
    FName PrimaryFactionId;
    TArray<FFWPersonalReputation> PersonalReputations;
};
```

### FFWAttitudeChangeEvent

```cpp
struct FFWAttitudeChangeEvent
{
    FName SourceFactionId;
    FName TargetFactionId;
    EFWFactionAttitude OldAttitude;
    EFWFactionAttitude NewAttitude;
    float NewScore;
};
```

---

## Configuration

### Project Settings

Navigate to **Project Settings > Game > Faction System**:

| Setting | Description |
|---------|-------------|
| `PersistenceHandlerClass` | Subclass of `UFWFactionPersistenceHandler` to instantiate. Leave empty to disable persistence |

---

## Debug Tools

Available in non-shipping builds only.

### Console Commands

| Command | Description |
|---------|-------------|
| `FW.Faction.Status` | Print faction subsystem status |
| `FW.Faction.Matrix` | Dump full reputation matrix |
| `FW.Faction.SetRep <A> <B> <Value>` | Set reputation between factions |
| `FW.Faction.Info <ActorName>` | Show faction info for an actor |
| `FW.Faction.SetFaction <ActorName> <FactionId>` | Set actor's faction |
| `FW.Faction.Debug` | Toggle debug HUD |

### Debug HUD

Toggle with `FW.Faction.Debug`. Renders:
- Color-coded debug capsules on faction actors
- Attitude matrix summary
- Reputation scores for nearby actors
- Faction membership counts

---

## Architecture

```
UFWFactionSettings (Project Settings)
    +-- PersistenceHandlerClass -> UFWFactionPersistenceHandler

UFWFactionSubsystem (World Subsystem)
    +-- FactionDefinitions (loaded from AssetManager)
    |       +-- UFWFactionDefinition[] (DataAssets)
    +-- ReputationMatrix ("SourceId:TargetId" -> Score)
    +-- AttitudeCache (invalidated on rep changes)
    +-- ComponentRegistry (FactionId -> Components[])
    +-- PersistenceHandler

Actors
    +-- UFWFactionComponent
            - CurrentFactionId (replicated to all)
            - PersonalReputations (replicated to owner)
            - IGenericTeamAgentInterface bridge
```

---

## Automated Tests

Run from UE5 Session Frontend > Automation tab or via command line:

```
-ExecCmds="Automation RunTests FWFactionSystem"
```

20+ tests covering: reputation threshold mapping (default + custom, boundary conditions, extremes), team attitude conversion, relationship key format, attitude display names, color distinctness, all struct defaults, DataAsset validation, settings singleton, blueprint library null safety, and operation result enums.
