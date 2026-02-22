# FW GAS System

Comprehensive Gameplay Ability System framework with attribute sets, combo system, ability queueing, modular actors, and Game Feature integration for Unreal Engine 5.

## Status: Near Ready

## Overview

FWGASSystem wraps and extends Unreal's Gameplay Ability System (GAS) with production-ready components for RPG and action games. It provides pre-built attribute sets, an enhanced ability system component, input binding, combo chains, ability queueing, modular actor base classes, Game Feature actions, and HUD widgets — all fully Blueprint-exposed.

## Dependencies

| Module | Required |
|--------|----------|
| GameplayAbilities | Yes |
| GameplayTags | Yes |
| GameplayTasks | Yes |
| EnhancedInput | Yes |
| ModularGameplay | Yes |

## Installation

1. Copy the `FWGASSystem` folder into your project's `Plugins/` directory
2. Enable the plugin in your `.uproject` file
3. Add `"FWGASSystem"` to your module's `Build.cs` dependencies
4. Ensure GameplayAbilities, EnhancedInput, and ModularGameplay plugins are enabled

## Quick Start

```cpp
// Use a modular character base class
class AMyCharacter : public AFWModularCharacter
{
    UPROPERTY(VisibleAnywhere)
    UFWGASCoreComponent* CoreComponent;

    UPROPERTY(VisibleAnywhere)
    UFWAbilityInputBindingComponent* InputBinding;

    AMyCharacter()
    {
        CoreComponent = CreateDefaultSubobject<UFWGASCoreComponent>(TEXT("CoreComponent"));
        InputBinding = CreateDefaultSubobject<UFWAbilityInputBindingComponent>(TEXT("InputBinding"));
    }
};

// Bind events
CoreComponent->OnHealthChange.AddDynamic(this, &AMyCharacter::OnHealthChanged);
CoreComponent->OnDeath.AddDynamic(this, &AMyCharacter::OnDeath);
CoreComponent->OnAbilityActivated.AddDynamic(this, &AMyCharacter::OnAbilityUsed);

// Grant abilities via data asset
UFWAbilitySet* AbilitySet = LoadObject<UFWAbilitySet>(...);
FFWAbilitySetHandle Handle;
AbilitySet->GrantToAbilitySystem(GetAbilitySystemComponent(), Handle);
```

## Components

### UFWAbilitySystemComponent

Extended `UAbilitySystemComponent` with startup ability/effect grants, ability set support, and combo system integration.

| Function | Description |
|----------|-------------|
| `GrantDefaultAbilitiesAndAttributes(Owner, Avatar)` | Grant configured startup abilities and attributes |
| `GrantDefaultAbilitySets(Owner, Avatar)` | Grant configured ability sets |

**Properties:**
- `DefaultAbilities` — Startup abilities with input bindings (`TArray<FFWAbilityInputMapping>`)
- `DefaultAttributes` — Startup attribute sets with optional init data (`TArray<FFWAttributeSetDefinition>`)
- `StartupEffects` — Gameplay effects applied on init (`TArray<TSubclassOf<UGameplayEffect>>`)
- `GrantedAbilitySets` — Data-driven ability sets (`TArray<UFWAbilitySet*>`)
- `ReplicationMode` — Full, Mixed (default), or Minimal

---

### UFWGASCoreComponent

Central event aggregation component. Caches actor references and broadcasts GAS events for easy Blueprint binding.

#### Attribute Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `GetHealth()` | `float` | Current health |
| `GetMaxHealth()` | `float` | Maximum health |
| `GetStamina()` | `float` | Current stamina |
| `GetMaxStamina()` | `float` | Maximum stamina |
| `GetMana()` | `float` | Current mana |
| `GetMaxMana()` | `float` | Maximum mana |
| `GetAttributeValue(Attribute)` | `float` | Base value of any attribute |
| `GetCurrentAttributeValue(Attribute)` | `float` | Final value with modifiers |
| `IsAlive()` | `bool` | Health > 0 |

#### Ability Management

| Function | Description |
|----------|-------------|
| `GrantAbility(AbilityClass, Level)` | Grant a gameplay ability |
| `ClearAbility(AbilityClass)` | Remove a gameplay ability |
| `ClearAbilities(AbilityClasses)` | Remove multiple abilities |
| `ActivateAbilityByClass(Class, OutAbility, bAllowRemote)` | Activate ability by class |
| `ActivateAbilityByTags(Tags, OutAbility, bAllowRemote)` | Activate ability by gameplay tags |
| `IsUsingAbilityByClass(Class)` | Check if ability is active |
| `IsUsingAbilityByTags(Tags)` | Check if ability with tags is active |
| `GetActiveAbilitiesByClass(Class)` | Get all active instances of ability |
| `GetActiveAbilitiesByTags(Tags)` | Get active abilities matching tags |

#### Attribute Modification

| Function | Description |
|----------|-------------|
| `SetAttributeValue(Attribute, Value)` | Set base attribute value |
| `ClampAttributeValue(Attribute, Min, Max)` | Clamp attribute within range |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnDeath` | *(none)* | Character died |
| `OnDamage` | `Amount, SourceCharacter, Tags` | Damage received |
| `OnHealthChange` | `DeltaValue, EventTags` | Health changed |
| `OnStaminaChange` | `DeltaValue, EventTags` | Stamina changed |
| `OnManaChange` | `DeltaValue, EventTags` | Mana changed |
| `OnFervorChange` | `DeltaValue, EventTags` | Fervor changed |
| `OnAttributeChange` | `Attribute, DeltaValue, EventTags` | Any attribute changed |
| `OnAbilityActivated` | `Ability` | Ability started |
| `OnAbilityEnded` | `Ability` | Ability ended |
| `OnAbilityFailed` | `Ability, ReasonTags` | Ability failed to activate |
| `OnAbilityCommit` | `Ability` | Ability committed (cost paid) |
| `OnCooldownStart` | `Ability, Tags, TimeRemaining, Duration` | Cooldown started |
| `OnCooldownEnd` | `Ability, Tag, Duration` | Cooldown ended |
| `OnGameplayEffectAdded` | `AssetTags, GrantedTags, Handle` | Effect applied |
| `OnGameplayEffectRemoved` | `AssetTags, GrantedTags, Handle` | Effect removed |
| `OnGameplayEffectStackChange` | `AssetTags, GrantedTags, Handle, NewCount, OldCount` | Effect stack changed |
| `OnGameplayEffectTimeChange` | `AssetTags, GrantedTags, Handle, NewTime, NewDuration` | Effect duration changed |
| `OnGameplayTagChange` | `Tag, NewCount` | Gameplay tag added/removed |

---

### UFWAbilityInputBindingComponent

Maps Enhanced Input actions to gameplay abilities for automatic input-driven activation.

| Function | Description |
|----------|-------------|
| `SetInputBinding(InputAction, TriggerEvent, AbilityHandle)` | Bind an input action to an ability |
| `ClearInputBinding(AbilityHandle)` | Remove ability input binding |

---

### UFWAbilityQueueComponent

Manages ability queueing — allows players to queue the next ability while the current one is still playing.

| Function | Description |
|----------|-------------|
| `OpenAbilityQueue()` | Enable ability queueing |
| `CloseAbilityQueue()` | Disable ability queueing |
| `UpdateAllowedAbilitiesForAbilityQueue(Abilities)` | Set which abilities can be queued |
| `SetAllowAllAbilitiesForAbilityQueue(bool)` | Allow any ability to be queued |
| `IsAbilityQueueOpened()` | Check if queue is open |
| `GetCurrentQueuedAbility()` | Get the currently queued ability |

Integrates with `UFWAbilityQueueNotifyState` anim notify for montage-driven queue windows.

---

### UFWComboManagerComponent

Manages melee combo chains with full networking support (Server RPC + Multicast).

| Function | Description |
|----------|-------------|
| `IncrementCombo()` | Advance to next combo in chain |
| `ResetCombo()` | Reset combo index to 0 |
| `ActivateComboAbility(AbilityClass, bAllowRemote)` | Activate the next combo ability |
| `SetComboIndex(Index)` | Set combo index directly |
| `GetCurrentActiveComboAbility()` | Get the active combo ability |

**Replicated State:** `ComboIndex`, `bComboWindowOpened`, `bShouldTriggerCombo`, `bRequestTriggerCombo`, `bNextComboAbilityActivated`

Integrates with animation notifies:
- `UFWComboWindowNotifyState` — Opens/closes combo input window in montages
- `UFWTriggerComboNotify` — Triggers the next combo if player registered input

---

### UFWLinkAnimLayersComponent

Links animation layer classes to the owner's skeletal mesh component.

| Function | Description |
|----------|-------------|
| `LinkAnimLayer(AnimClass)` | Link a single animation layer |
| `UnlinkAnimLayer(AnimClass)` | Unlink a single animation layer |

## Data Assets

### UFWAbilitySet

Reusable data-driven collections of abilities, attributes, effects, and tags.

| Property | Type | Description |
|----------|------|-------------|
| `GrantedAbilities` | `TArray<FFWGameFeatureAbilityMapping>` | Abilities with input bindings and levels |
| `GrantedAttributes` | `TArray<FFWGameFeatureAttributeSetMapping>` | Attribute sets with optional DataTable init |
| `GrantedEffects` | `TArray<FFWGameFeatureGameplayEffectMapping>` | Gameplay effects with levels |
| `OwnedTags` | `FGameplayTagContainer` | Tags granted while set is active |

| Function | Description |
|----------|-------------|
| `GrantToAbilitySystem(ASC, OutHandle)` | Grant all contents to an ASC |
| `RemoveFromAbilitySystem(ASC, Handle)` | Remove all granted contents (static) |
| `HasInputBinding()` | Check if any ability has input action |

### UFWGameplayAbility

Extended gameplay ability with effect container system and ability queueing support.

| Property | Type | Description |
|----------|------|-------------|
| `bEnableAbilityQueue` | `bool` | Enable ability queueing on end |
| `EffectContainerMap` | `TMap<FGameplayTag, FFWGameplayEffectContainer>` | Tagged effect containers |

| Function | Description |
|----------|-------------|
| `MakeEffectContainerSpec(Tag, EventData, Level)` | Look up container by tag and create spec |
| `ApplyEffectContainerSpec(Spec)` | Apply an effect container spec |
| `ApplyEffectContainer(Tag, EventData, Level)` | Shortcut: look up + apply in one call |

## Attribute Sets

### UFWAttributeSet

Pre-built RPG attribute set with replication and clamping.

| Attribute | Replicated | Description |
|-----------|-----------|-------------|
| `Health` | Yes | Current health |
| `MaxHealth` | Yes | Maximum health |
| `HealthRegenRate` | Yes | Health regeneration rate |
| `Stamina` | Yes | Current stamina |
| `MaxStamina` | Yes | Maximum stamina |
| `StaminaRegenRate` | Yes | Stamina regeneration rate |
| `Mana` | Yes | Current mana |
| `MaxMana` | Yes | Maximum mana |
| `ManaRegenRate` | Yes | Mana regeneration rate |
| `Damage` | No | Meta attribute (not replicated) |
| `StaminaDamage` | No | Meta attribute (not replicated) |

Extend `UFWAttributeSetBase` to create custom attribute sets with built-in clamping, execution data extraction, and proportional adjustment support.

## Modular Actor Base Classes

Ready-to-use base classes that implement `IAbilitySystemInterface` and `IGameplayTagAssetInterface`:

| Class | Base | Description |
|-------|------|-------------|
| `AFWModularCharacter` | `ACharacter` | Character with ASC (on self) |
| `AFWModularPlayerStateCharacter` | `ACharacter` | Character with ASC on PlayerState |
| `AFWModularPawn` | `APawn` | Pawn with ASC |
| `AFWModularDefaultPawn` | `ADefaultPawn` | Default pawn with ASC |
| `AFWModularActor` | `AActor` | Actor with ASC |
| `AFWModularPlayerState` | `APlayerState` | PlayerState-owned ASC |
| `AFWModularPlayerController` | `APlayerController` | Controller with ModularGameplay events |
| `AFWModularAIController` | `AAIController` | AI controller with ASC |
| `AFWModularGameMode` | `AGameMode` | Game mode base |
| `AFWModularGameModeBase` | `AGameModeBase` | Game mode base (simplified) |
| `AFWModularGameState` | `AGameState` | Game state base |
| `AFWModularGameStateBase` | `AGameStateBase` | Game state base (simplified) |

All support configurable `ReplicationMode` (Full, Mixed, Minimal).

## Game Feature Actions

Data-driven actions for modular gameplay features:

### UFWGameFeatureAction_AddAbilities

Dynamically grants abilities, attributes, effects, and ability sets to actors when a Game Feature activates.

```cpp
UPROPERTY(EditAnywhere)
TArray<FFWGameFeatureAbilitiesEntry> AbilitiesList;
// Each entry: ActorClass -> Abilities + Attributes + Effects + AbilitySets
```

### UFWGameFeatureAction_AddAnimLayers

Dynamically links animation layers to actors when a Game Feature activates.

### UFWGameFeatureAction_AddInputMappingContext

Adds Enhanced Input mapping contexts when a Game Feature activates.

## Target Types

| Class | Description |
|-------|-------------|
| `UFWTargetType_UseOwner` | Targets the ability owner |
| `UFWTargetType_UseEventData` | Targets from gameplay event data |

Extend `UFWTargetType` for custom targeting logic.

## Animation Notifies

| Notify | Type | Description |
|--------|------|-------------|
| `UFWAbilityQueueNotifyState` | State | Opens/closes ability queue window during montage |
| `UFWComboWindowNotifyState` | State | Opens/closes combo input window |
| `UFWTriggerComboNotify` | Instant | Triggers next combo if input was queued |

## UI Widgets

### UFWUserWidget

Base widget class with automatic ASC event binding. Override `RegisterAbilitySystemDelegates()` to add custom listeners.

**Blueprint Events:** `OnAbilitySystemInitialized`, `OnAttributeChange`, `OnGameplayEffectAdded/Removed`, `OnGameplayEffectStackChange`, `OnGameplayTagChange`, `OnCooldownStart/End`

### UFWUWHud

Specialized HUD widget with optional auto-binding for Health, Stamina, and Mana bars and text.

### Debug Widgets

- `UFWUWDebugAbilityQueue` — Visualizes ability queue state
- `UFWUWDebugComboWidget` — Visualizes combo system state
- Toggle via `UFWConsoleManagerSubsystem` console commands

## Blueprint Function Library

`UFWBlueprintFunctionLibrary` provides static helpers:

**Component Getters:** `GetFWAbilitySystemComponent`, `GetComboManagerComponent`, `GetFWGASCoreComponent`, `GetAbilityQueueComponent`, `GetAbilityInputBindingComponent`

**Tag Helpers:** `AddLooseGameplayTagsToActor`, `RemoveLooseGameplayTagsFromActor`, `HasMatchingGameplayTag`, `HasAnyMatchingGameplayTag`

**Attribute Helpers:** `GetDebugStringFromAttribute`, `GetAllAttributes`

**Gameplay Cue Helpers:** `ExecuteGameplayCueForActor`, `AddGameplayCue`, `RemoveGameplayCue`, `RemoveAllGameplayCues`

## Configuration

### Developer Settings

`UFWGASDeveloperSettings` (Project Settings > Plugins > FW GAS System):

| Setting | Default | Description |
|---------|---------|-------------|
| `bHideFWAttributeSetInDetailsView` | false | Hide default attribute set in editor dropdowns |
| `bEnableEditorToolbarButton` | true | Show toolbar button |
| `bEnableEditorStatusBarButton` | true | Show status bar button |

## Architecture

```
Input Layer                  Ability Layer                 Data Layer
───────────                  ─────────────                 ──────────
EnhancedInput     ──►  UFWAbilitySystemComponent  ◄──  UFWAbilitySet
       │                        │                         (DataAsset)
UFWAbilityInput        UFWGameplayAbility
BindingComponent              │
                     UFWComboManagerComponent
                              │
                     UFWAbilityQueueComponent

Event Layer                  Actor Layer
───────────                  ───────────
UFWGASCoreComponent   AFWModularCharacter
(Event Aggregation)   AFWModularPlayerState
       │              AFWModularAIController
  UFWUserWidget       (IAbilitySystemInterface)
  (UI Binding)
```

## Source Files

| File | Description |
|------|-------------|
| `FWAbilitySystemComponent.h/cpp` | Extended ASC with startup grants |
| `FWGASCoreComponent.h/cpp` | Event aggregation component |
| `FWGameplayAbility.h/cpp` | Extended ability with effect containers |
| `FWAbilitySet.h/cpp` | Data-driven ability/attribute/effect sets |
| `FWAttributeSetBase.h/cpp` | Abstract attribute set base |
| `FWAttributeSet.h/cpp` | Pre-built RPG attribute set |
| `FWAbilityInputBindingComponent.h/cpp` | Input-to-ability binding |
| `FWAbilityQueueComponent.h/cpp` | Ability queueing system |
| `FWComboManagerComponent.h/cpp` | Combo chain management |
| `FWLinkAnimLayersComponent.h/cpp` | Animation layer linking |
| `FWTargetType.h/cpp` | Targeting types |
| `FWAbilitySystemUtils.h/cpp` | Static utility functions |
| `FWBlueprintFunctionLibrary.h/cpp` | Blueprint function library |
| `FWGASDeveloperSettings.h/cpp` | Project settings |
| `FWModular*.h/cpp` | Modular actor base classes |
| `FWGameFeatureAction_*.h/cpp` | Game Feature actions |
| `FW*NotifyState.h/cpp` | Animation notifies |
| `FWUW*.h/cpp` | UI widgets |
